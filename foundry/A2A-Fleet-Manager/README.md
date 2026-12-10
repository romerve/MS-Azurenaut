# Fleet operations: deploy two Foundry agents, with an optional third specialist

**Synthetic lab only. All fleet records, locations, quantities and names below are fictional test fixtures. No Azure resources were deployed for this guide.**

Build two **ordinary prompt agents** in **Foundry (new)** for fleet managers. **Agent A, Fleet Operations**, is the entry point for operating status, breakdowns, inspection reports and approved equipment records. It calls **Agent B, Service & Cost**, to explain service orders and compare corrective and preventive maintenance (PM) history. A separate reverse test asks B to request one narrow status summary from A. Neither agent calls back when it receives a leaf request. Each agent has a stable endpoint and its own Entra **Agent ID**; native A2A uses Entra tokens and Azure RBAC, not API keys or delegated user tokens.

Steps 1–4 use fixed synthetic records baked into prompts to prove the A2A path. They provision **no fleet connectors** and do **not** establish account entitlement, human triage or a production release boundary. [Step 5](#5-apply-the-pattern-to-a-fleet-pilot) shows how to add those controls outside the model before onboarding any fleet data.

**Recommendation:** Two agents are enough for the initial read-only pilot. Add **Agent C, Inspection & Equipment Evidence**, only when the workflow needs a separate fleet-safety/equipment owner, narrower data permissions, its own evaluation/release process, or an independent audit trail. Keep Operations as the entry point and Service & Cost as the owner of service orders, towing, PM and replacement comparisons. Don't add an agent for each topic; a scoped tool or deterministic service is enough when ownership and controls don't change.

**Identity distinction:** The primary route uses the Foundry-issued `instance_identity` via `AgenticIdentityToken`. That is not an Azure user-assigned managed identity you create and attach. If your requirement is an Azure managed identity, see [the two alternatives](#if-you-require-an-azure-managed-identity) below. Don't treat the identity types as interchangeable.

## 1. Prepare two lab projects

Use a single Entra tenant, an Azure subscription, and two new-model Foundry projects in the same supported region for this lab. They can share a Foundry account; use separate projects to make the two directions and inherited RBAC easier to inspect. Agent-level RBAC also makes a same-project setup possible; project-level grants in a shared project are not isolation between agents. Use lab-only resources with network access from your tester and between the Foundry service and the targets. Don't open access on an existing protected project to make the lab work.

- Follow the [prompt agent quickstart][prompt]. In each project, use **Manage > Project details** to copy the Resource ID, and **Build > Models** to find or deploy a tool-capable model supported in that project. Use deployment names, not catalog labels. Check the [regional/tool/model matrix and quotas][regions] before deploying; availability varies by region, model and subscription capacity. Use a region in the intersection rather than assuming availability from a region name.
- The author needs **Foundry User** on both projects for agents and **Foundry Project Manager** on the source projects for connections. The person creating role assignments also needs `Microsoft.Authorization/roleAssignments/write` at the relevant scope. A consumer-only tester needs **Foundry Agent Consumer** on whichever endpoint they personally invoke. Use a separate, unprivileged test identity for denied control tests.
- In both projects, enable trace capture before testing: **Build > Agents > Traces > Connect**, then create or connect Application Insights per [tracing setup][trace]. Use only synthetic inputs; the lab incurs model and potentially monitoring charges if you run it.
- The `a2a` tool and wire protocol **1.0** are GA; **0.3** / `a2a_preview` remains preview and is the inbound default when the wire version isn't selected. Use v1.0, JSON-RPC, text, and blocking calls. Foundry inbound A2A v1.0 does not support SSE, file payloads, HTTP+JSON or gRPC. `api-version=v1` on the Foundry data plane is separate from wire `A2A-Version: 1.0`; the documented ARM connection example still uses `2025-04-01-preview`. [Inbound][incoming] · [Outbound][outgoing]

Use Azure CLI, `curl`, `jq`, and Python in a dedicated lab shell. Replace the placeholders below with your own lab values. No `azd` extension or classic workflow builder is required. Run the CLI and Python on a signed-in workstation, not in the agents.

```bash
set -euo pipefail
az login --tenant '<lab-tenant-id>'
export A_PROJECT='https://<account-a>.services.ai.azure.com/api/projects/<project-a>'
export B_PROJECT='https://<account-b>.services.ai.azure.com/api/projects/<project-b>'
export A_SCOPE='/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<account-a>/projects/<project-a>'
export B_SCOPE='/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<account-b>/projects/<project-b>'
export A_AGENT='lab-fleet-ops' B_AGENT='lab-service-cost'
export A_MODEL='<model-deployment-in-a>' B_MODEL='<model-deployment-in-b>'
export A_CONNECTION='to-lab-service-cost' B_CONNECTION='to-lab-fleet-ops'
export A_A2A="$A_PROJECT/agents/$A_AGENT/endpoint/protocols/a2a"
export B_A2A="$B_PROJECT/agents/$B_AGENT/endpoint/protocols/a2a"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'azure-ai-projects>=2.5.0' azure-identity
```

## 2. Create both agents, then enable inbound A2A

Save the following as `lab_agents.py`. It first creates both agents without tools, so both identities and endpoints exist before the connections are wired. Later, the same script creates a new tool-enabled version of each. Run it only against freshly named lab agents. The optional C configuration isn't used unless you run Step 6. `AzureCliCredential` is the **author/tester** credential, not the identity the A2A connection uses.

```python
import os
import sys

from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import A2ATool, PromptAgentDefinition
from azure.identity import AzureCliCredential

CONFIG = {
    "A": {
        "instructions": (
            "For exactly 'LEAF_STATUS DEMO-UNIT', return "
            "'OPS_OK: breakdown recorded; recovery complete; in service bay' "
            "without any tool. This is a recorded status, not a clearance. "
            "For exactly 'ENTRY_EXPLAIN DEMO-ORDER', call the only A2A tool once "
            "with exactly 'LEAF_COST DEMO-ORDER', then relay its actual answer, "
            "including source IDs. Never invent a result or retry a tool failure."
        ),
        "entry": "ENTRY_EXPLAIN DEMO-ORDER",
    },
    "B": {
        "instructions": (
            "For exactly 'LEAF_COST DEMO-ORDER', answer from these synthetic "
            "records without any tool: COST_OK; order DEMO-ORDER for DEMO-UNIT "
            "totals USD 1,100: towing USD 300, labor USD 500, parts USD 250, "
            "fees USD 50. DEMO-TOW: pickup at Sample Depot, 20 billed km to "
            "Sample Workshop. Tow: USD 100 hookup + 20 km at USD 10/km. "
            "DEMO-ASSET: four years in service at the event. DEMO-PM: "
            "last scheduled PM recorded complete six weeks earlier; age and "
            "PM history do not establish why the breakdown occurred. "
            "For exactly 'ENTRY_STATUS DEMO-UNIT', call the only A2A tool once "
            "with exactly 'LEAF_STATUS DEMO-UNIT', then relay its actual answer. "
            "Never invent a result or retry a tool failure."
        ),
        "entry": "ENTRY_STATUS DEMO-UNIT",
    },
    "C": {
        "instructions": (
            "For exactly 'LEAF_INSPECTION DEMO-REPORT', return "
            "'EVIDENCE_OK: inspection reports a loose mounting bracket on "
            "DEMO-UNIT; no qualified disposition recorded. Refer to qualified "
            "fleet review under fleet policy.' Do not classify roadworthiness, "
            "clear, dispatch, authorize equipment moves, or call tools."
        ),
    },
}

mode = sys.argv[1] if len(sys.argv) > 1 else ""
allowed = {
    "base": {"A", "B", "C"},
    "wire": {"A", "B"},
    "test": {"A", "B"},
    "wire-evidence": {"A"},
    "test-evidence": {"A"},
}
sides = sys.argv[2:] or (["A"] if mode.endswith("-evidence") else ["A", "B"])
if mode not in allowed or not set(sides) <= allowed[mode]:
    raise SystemExit(
        "Usage: python lab_agents.py {base|wire|test|wire-evidence|test-evidence} [side ...]"
    )

with AzureCliCredential() as credential:
    for side in sides:
        cfg = CONFIG[side]
        name = os.environ[f"{side}_AGENT"]
        with AIProjectClient(
            endpoint=os.environ[f"{side}_PROJECT"], credential=credential
        ) as project:
            if mode in {"test", "test-evidence"}:
                entry = (
                    "ENTRY_INSPECTION DEMO-REPORT"
                    if mode == "test-evidence"
                    else cfg["entry"]
                )
                with project.get_openai_client(agent_name=name) as client:
                    response = client.responses.create(
                        input=entry, tool_choice="required"
                    )
                    print(side, response.id, response.output_text)
                    print("Output item types:", [item.type for item in response.output])
                continue

            instructions = cfg["instructions"]
            tools = []
            if mode in {"wire", "wire-evidence"}:
                connection_names = [os.environ[f"{side}_CONNECTION"]]
                if mode == "wire-evidence":
                    connection_names.append(os.environ["A_TO_C_CONNECTION"])
                    instructions = instructions.replace(
                        "only A2A tool", "Service & Cost A2A tool"
                    )
                    instructions += (
                        " For exactly 'ENTRY_INSPECTION DEMO-REPORT', call the "
                        "Inspection & Equipment Evidence A2A tool once with exactly "
                        "'LEAF_INSPECTION DEMO-REPORT', then relay its actual answer."
                    )
                for connection_name in connection_names:
                    connection = project.connections.get(connection_name)
                    tools.append(
                        A2ATool(a2a_version="1.0", project_connection_id=connection.id)
                    )
            instructions += " For any other input, reply UNSUPPORTED without calling a tool."
            agent = project.agents.create_version(
                agent_name=name,
                definition=PromptAgentDefinition(
                    model=os.environ[f"{side}_MODEL"],
                    instructions=instructions,
                    tools=tools,
                ),
            )
            print(side, agent.name, agent.version)
```

This uses the [prompt quickstart][prompt], [GA tool docs][outgoing] and [Azure SDK sample][sdk]. The sample's comments and event labels still mention preview in places; use its actual `A2ATool(a2a_version="1.0", …)` construction, not its preview labels as an assertion about the GA response schema.

```bash
python lab_agents.py base

ai_token() {
  az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv
}

enable_a2a() {
  local project=$1 agent=$2 skill=$3 description=$4
  jq -n --arg skill "$skill" --arg description "$description" '{
    agent_card: {version:"1.0", description:$description,
      skills:[{id:$skill,name:$skill,description:$description}]},
    agent_endpoint: {protocol_configuration:{responses:{},a2a:{}}}
  }' | curl -fsS -X PATCH "$project/agents/$agent?api-version=v1" \
    -H "Authorization: Bearer $(ai_token)" -H 'Content-Type: application/json' \
    --data-binary @- >/dev/null
}
enable_a2a "$A_PROJECT" "$A_AGENT" 'unit-status' 'Return recorded synthetic status for DEMO-UNIT.'
enable_a2a "$B_PROJECT" "$B_AGENT" 'service-cost' 'Service & Cost: explain synthetic service order DEMO-ORDER.'

agent_details() {
  curl -fsS "$1/agents/$2?api-version=v1" -H "Authorization: Bearer $(ai_token)"
}
A_PRINCIPAL=$(agent_details "$A_PROJECT" "$A_AGENT" | jq -er '.instance_identity.principal_id')
B_PRINCIPAL=$(agent_details "$B_PROJECT" "$B_AGENT" | jq -er '.instance_identity.principal_id')
test "$A_PRINCIPAL" != "$B_PRINCIPAL"
for target in "$A_A2A" "$B_A2A"; do
  curl -fsS "$target/agentCard/v1.0" -H "Authorization: Bearer $(ai_token)" \
    | jq -e '{name,description,skills,protocolVersion,supportedInterfaces}'
done
```

Inspect each card for the correct synthetic skill and v1.0 interface (use the version-specific path, not `/.well-known/…`). The card's authored `version` is metadata, not the wire version. The direct card GET requires Entra authentication and access. A native Foundry-to-Foundry connection stores the **base** URL and resolves its own card; don't supply a separate agent-card path or credential flag. If `instance_identity` is missing, stop and confirm you created new-model agents. Legacy Agent Applications can change principal when published; they aren't this lab. [Incoming setup][incoming] · [Migration and identities][migration]

**Publish/version selection:** Open each agent in Foundry and expand **Publish** to inspect endpoint and routing configuration. For new-model agents the endpoint is already live; no separate Agent Application or Teams/M365 publish is required. Leave **Always use latest** enabled during this lab, or after Step 3 select the tool-enabled version via the version-selector arrow. Check `agent_endpoint` with `agent_details` if routing looks wrong and keep the standard Foundry Azure RBAC endpoint scheme (`AzureRbac` or its `Entra` alias), not Agent Blueprint delegated auth. Pinning controls the default version, not authorization to older versions. At this time inbound A2A and agent-card setup require API/SDK, not the portal. [Endpoint configuration][configure]

## 3. Create two outbound connections and wire the tools

In Foundry (new), the documented connection location is **Tools > Connect tool > Custom > Agent2Agent (A2A) > Create**. In project A use B's base URL; in B use A's. Set agent identity (app-only) with audience `https://ai.azure.com` if your portal exposes those settings. Use the REST commands below as the reproducible setup instead of also creating duplicates in the UI. The connection belongs to the **caller**, and the RBAC grant belongs on the **target**.

```bash
arm_token() {
  az account get-access-token --scope https://management.azure.com/.default \
    --query accessToken -o tsv
}
connect_a2a() {
  local scope=$1 name=$2 target=$3
  jq -n --arg target "$target" '{
    properties:{authType:"AgenticIdentityToken",category:"RemoteA2A",
      target:$target,audience:"https://ai.azure.com",Credentials:{},metadata:{}}
  }' | curl -fsS -X PUT \
    "https://management.azure.com$scope/connections/$name?api-version=2025-04-01-preview" \
    -H "Authorization: Bearer $(arm_token)" -H 'Content-Type: application/json' \
    --data-binary @- >/dev/null
}
connect_a2a "$A_SCOPE" "$A_CONNECTION" "$B_A2A"
connect_a2a "$B_SCOPE" "$B_CONNECTION" "$A_A2A"
python lab_agents.py wire

A_TARGET_SCOPE="$A_SCOPE/agents/$A_AGENT"
B_TARGET_SCOPE="$B_SCOPE/agents/$B_AGENT"
CONSUMER_ROLE='eed3b665-ab3a-47b6-8f48-c9382fb1dad6' # Foundry Agent Consumer
grant_a2a() {
  az role assignment create --assignee-object-id "$1" \
    --assignee-principal-type ServicePrincipal --role "$CONSUMER_ROLE" \
    --scope "$2" --query id -o tsv
}
```

| Direction | Connection lives in | Runtime principal (object ID) | Grant scope |
| --- | --- | --- | --- |
| A → B | A | `A_PRINCIPAL` | `B_TARGET_SCOPE` |
| B → A | B | `B_PRINCIPAL` | `A_TARGET_SCOPE` |

Grant the **Foundry Agent Consumer** role at the target agent scope as above. Project scope is documented but grants access to every agent endpoint in that project. Do not assign the reverse pairing or use `client_id` as the RBAC assignee. The app-only connection audience is `https://ai.azure.com`; a direct caller using Azure Identity requests **`https://ai.azure.com/.default`**. ARM tokens are only for creating the connection, not invoking agents. [Inbound RBAC][incoming] · [Outbound connection][outgoing]

## 4. Verify authorization and both directions independently

1. **Denied baseline.** Before either runtime grant exists, run `python lab_agents.py test A` and `python lab_agents.py test B` separately. The author can start both agents, but the remote tool should fail authorization. The client may show an exception, an error item or a synthesized failure; inspect the A2A tool trace. A rejection at the source endpoint isn't this test. Separately, try the authenticated card GET using an unprivileged same-tenant test principal and verify rejection; a GET with no token should also fail. These two controls don't prove the runtime identity.
2. **Grant only A → B.** Run `A_TO_B_ASSIGNMENT=$(grant_a2a "$A_PRINCIPAL" "$B_TARGET_SCOPE")`. Allow up to 10 minutes for ordinary RBAC propagation and retry with a new request. `python lab_agents.py test A` should yield `COST_OK` and the USD 1,100 breakdown in Step 5. `python lab_agents.py test B` should still fail at its remote tool. If both work, inspect broader or inherited grants in Azure IAM and the connection auth type; don't claim isolation.
3. **Grant B → A.** Run `B_TO_A_ASSIGNMENT=$(grant_a2a "$B_PRINCIPAL" "$A_TARGET_SCOPE")` and repeat both tests after propagation. B should now yield `OPS_OK` and the recorded service-bay status; A should still pass. B's smoke request is started independently by the tester, never as part of the cost request. Keep both assignment IDs for cleanup. For a second negative after success, remove **only** the B → A lab grant, wait for propagation, and check that only B → A fails. Restore only if keeping the lab.
4. **Collect proof.** Record the source response ID, UTC timestamp, agent versions, expected marker, the A2A tool call/result or authorization error span, and the target-side invocation with its leaf intent and no outbound A2A span. In **Traces** inspect both projects; use trace/request/context IDs if exposed and correlate by time, agent/version and the synthetic message otherwise. Don't assume cross-project trace IDs are joined or that a span exposes the caller object ID. If no caller ID is logged, the one-grant-at-a-time experiment plus the connection auth mode and RBAC assignment are the evidence. Final text alone is not proof.

The two entry requests use `tool_choice="required"` on their **outer Responses** calls only. The remote messages carry only leaf intents and do not request a tool. No request should produce a nested callback. Prompt routing is not a hard security bound; if traces contain repeated/nested calls, stop rather than accepting the lab as passed. For production where recursion must be impossible, enforce one-hop/intent routing in deterministic code or put leaf operations on endpoints without outbound tools. Never carry this lab's prompt-only guard over as a security control.

## 5. Apply the pattern to a fleet pilot

### Synthetic example: why did this service order cost USD 1,100?

Fleet manager: “What drove the cost of this service order?” Fleet Operations resolves the authorized unit and order, then routes one cost-explanation request to Service & Cost, which reads these **synthetic** records:

| Record | What it establishes |
| --- | --- |
| `DEMO-ORDER` · service order | Tow 300 + labor 500 + parts 250 + fees 50 = **USD 1,100**. Tow is about **27%** of the total; labor is the largest single category. |
| `DEMO-TOW` · tow invoice | Pickup at Sample Depot; destination Sample Workshop. **20 billed km** at USD 10/km + USD 100 hookup = **USD 300**. Billed distance is not independent GPS verification. |
| `DEMO-ASSET` · asset register | **Four years** in service at the event. |
| `DEMO-PM` · maintenance history | Latest scheduled PM recorded complete **six weeks** before the event. One completed record does not establish maintenance quality or the cause of failure. |

Example answer: “The order totaled USD 1,100. Labor accounted for USD 500 and the tow for USD 300 (about 27%). The tow invoice lists Sample Depot to Sample Workshop, 20 billed km. The unit had been in service for four years and its last scheduled PM was recorded complete six weeks earlier. These records explain the bill, not the cause of the breakdown.” Show authorized record references and flag missing or disputed charges instead of estimating them.

For a replacement question, use a comparable time window and normalize exposure. In a separate fictional cohort, three units of Type X logged four corrective repairs and USD 4,000 over 40,000 km (one repair and USD 1,000 per 10,000 km); three units of Type Y logged three repairs and USD 3,000 over 60,000 km (0.5 repairs and USD 500 per 10,000 km). Check recorded PM completion for each cohort over the same window. Treat the differences as a **review signal**, not a model-level failure finding or buy/replace recommendation. Report cohort size, repeat incidents per unit, window and coverage; check duty cycles, payload, terrain, distance and age mix, warranty offsets, shop rates, missing invoices and downtime. Don't compare raw totals alone or infer causation from PM completion.

### Read tools and routing at the trusted boundary

These are proposed **application contracts**, not built-in Foundry tools. Implement and test them in a trusted app or tool service before using live records. Arguments below identify the requested record; identity and scope come from server-side verified context, never from arguments supplied by an agent.

| Fleet manager intent | Route / scoped read | Response boundary |
| --- | --- | --- |
| “Which units are operating or broken down?” | A: `list_unit_status(as_of)`; `get_breakdown(unit_ref)` | Return authorized units only, source timestamps and status; label stale or unknown data. No dispatch. |
| “What's the recorded rating for this removable attachment? Is the receiving unit listed in an approved record?” | A: `get_equipment_spec(asset_ref)`; `get_approved_fitment(asset_ref, from_unit_ref, to_unit_ref)` | Authorize equipment and both units separately. Return approved record, revision, configuration and units (e.g., `500 kg` rated load in a fictional spec); don't confuse rated load with the weight of the equipment. No approval inferred from rating or model name. Missing, conflicting or stale approval goes to qualified equipment staff; no move instructions. |
| “The inspection notes a loose mounting bracket. What does the record say?” | A: `get_inspection(report_ref)`; `get_triage_policy(policy_version)` | Present the reported defect, inspection/time, current recorded disposition (or unknown), and the fleet policy escalation path to qualified review. Do not assign a roadworthiness or dispatch outcome, clear the vehicle, or defer repair. If no reviewed disposition is available, say it is unresolved and needs qualified review under policy; the agent makes no state change. |
| “What made this service order expensive?” | A → B: `get_service_order(order_ref)`, `get_tow_invoice(tow_ref)`, `get_pm_history(unit_ref, window)` | Enforce service/cost access, verify every relation to the authorized unit and order, return itemized charges and provenance. |
| “Do some models have repeat repairs despite PM?” | A → B: `compare_repair_pm(cohort_ref, window)` | Use only authorized units and approved aggregates; return denominators, rates and caveats. Flag incomplete records and small cohorts; no procurement action. |
| “Check recorded recovery status” (deliberate reverse test only) | Trusted operator starts B → A: `get_recovery_status(unit_ref)` | Return only the approved status fields for the one authorized unit. No broad status list, new data access for B, or callback. Keep disabled in customer deployment unless needed. |

**Enforcement design:**

1. The front-door app verifies the signed-in user's token and maps the user and active customer/account selection to server-side entitlements for units, actions and record classes. Treat customer IDs, unit IDs, natural language and tool outputs as untrusted; authorize exact IDs and relationships on every read, including aggregate and equipment lookup. Fail closed on unknown, stale or missing context. Use a read-only data identity, parameterized queries and mandatory account/unit predicates, not unrestricted SQL or a prompt that says “only show this customer's data.”
2. The app chooses the allowed entry operation and delegation from a fixed route table. A trusted broker/tool layer correlates an opaque short-lived request reference with server-side state: user, account, allowed unit/order, operation, recipient and hop budget. Validate the authenticated workload identity and match the request binding again at each tool call; the reference alone confers no authority. Do not send bearer tokens, raw entitlement grants or reusable secrets in prompts. Native A2A app-only identity proves the calling workload, not the fleet manager. If the proposed managed runtime integration cannot supply a verifiable binding at the trusted boundary, keep regulated fleet access outside that path: retrieve approved scoped facts in the app and send only the minimum needed facts to Service & Cost, or use a broker-controlled invocation flow.
3. Enforce one A2A hop in the broker/orchestrator; leaf routes cannot delegate. Service & Cost cannot enumerate accounts or fetch general operations data. The lab's reverse role grants endpoint invocation, not permission to just one intent. Don't grant B access to the customer-facing Operations endpoint for a reverse pilot call unless the trusted boundary enforces the narrow status route; otherwise keep the reverse grant lab-only or use a dedicated, restricted status surface. If direct invocation, a different agent version or free-form routing could bypass these controls, don't expose that route to pilot users. Record correlation ID, route and hop count, source/target identities and versions, entitlement decision, approved record references, tool/call status and data freshness in restricted traces. Omit access tokens and redact raw invoices and inspection notes from telemetry.

### Internal-fleet trial and release gates

1. **Synthetic first.** Build two fictional accounts with overlapping unit labels and different unit/order relationships. Seed the tow fixture, a stale status, an inspection report with no reviewed disposition, an unknown equipment fitment, and a cohort with incomplete distance data. Check cost and distance math, record references, and human escalation text against fixtures. Do not wire write APIs or credentials that can update records.
2. **Prove denials at the server, not just in chat.** From test Account 1, request Account 2 by natural language and by exact order/unit ID; try swapping the `unit_ref` on an otherwise allowed request, requesting an equipment pair spanning accounts, expanding a cohort beyond permitted units, and replaying a request reference from another caller. Expect no foreign records, totals, existence hints or source references. The trusted tool trace must show a deny before data retrieval. Test that B cannot list units, that revoked access fails on the next checked request, and that neither wrong intent nor a leaf request can trigger another hop.
3. **Internal fleet, then customer evaluation.** After data-owner, security/privacy and fleet-safety approval, start with a small explicitly entitled internal cohort, read-only feeds, and a qualified reviewer comparing summaries against source systems and fleet policy. Track access-denial regressions, scope leaks, cost reconciliation, evidence freshness/completeness and escalation misses. Stop on any unauthorized disclosure, write attempt, invented equipment approval, or clearance/dispatch recommendation. Expand only once reviewers sign off and retention/access controls are verified. Do not treat internal approval as customer authorization.

## 6. Optional: add Inspection & Equipment Evidence

Keep the customer-facing routes **A → B** for service and cost, and **A → C** for inspection and equipment evidence. C is a leaf: **no outbound A2A tool, no grants on A or B, no dispatch or write operations**. There is no B → C or C → B route. Retire the reverse B → A smoke-test grant after Step 4 for a strictly acyclic lab; it is not part of the customer flow. If a separate reverse status-only route is needed later, use the narrow trusted boundary in Step 5; never invoke it as a callback.

### Deploy and authorize C

Repeat Step 1 for a third project in the same tenant, with a supported model, the author and tracing access described there, and no inherited consumer grants that invalidate the test. A third project is for clearer separation; the target-agent role scope below is still required for the narrow lab grant. Use the same Bash shell and `lab_agents.py` from Steps 1–4. If the lab B → A grant still exists, remove it with `az role assignment delete --ids "$B_TO_A_ASSIGNMENT"`, wait for propagation, and confirm `python lab_agents.py test B` is denied at A again. The runtime identity for A → C is **A's existing Entra Agent ID**, not the third project's managed identity or the tester.

```bash
export C_PROJECT='https://<account-c>.services.ai.azure.com/api/projects/<project-c>'
export C_SCOPE='/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<account-c>/projects/<project-c>'
export C_AGENT='lab-inspection-evidence' C_MODEL='<model-deployment-in-c>'
export A_TO_C_CONNECTION='to-lab-inspection-evidence'
export C_A2A="$C_PROJECT/agents/$C_AGENT/endpoint/protocols/a2a"

python lab_agents.py base C
enable_a2a "$C_PROJECT" "$C_AGENT" 'inspection-equipment-evidence' \
  'Inspection & Equipment Evidence: summarize synthetic inspection DEMO-REPORT.'
C_PRINCIPAL=$(agent_details "$C_PROJECT" "$C_AGENT" | jq -er '.instance_identity.principal_id')
test "$C_PRINCIPAL" != "$A_PRINCIPAL" && test "$C_PRINCIPAL" != "$B_PRINCIPAL"
C_TARGET_SCOPE="$C_SCOPE/agents/$C_AGENT"
curl -fsS "$C_A2A/agentCard/v1.0" -H "Authorization: Bearer $(ai_token)" \
  | jq -e '{name,description,skills,protocolVersion,supportedInterfaces}'

connect_a2a "$A_SCOPE" "$A_TO_C_CONNECTION" "$C_A2A"
python lab_agents.py wire-evidence
```

The connection is in A's project, targets C's A2A base URL and uses the same `AgenticIdentityToken` authentication and `https://ai.azure.com` audience as A → B. In A, check **Publish** routing: select the new A version with both tools if you're pinned; don't run the original `wire` mode on A afterward unless you intend to revert to one tool. C's stable endpoint needs no additional publish step.

**Verify isolation in order:**

1. Before granting A access to C, run `python lab_agents.py test-evidence A`. The trace should show **A → C authorization denied**; if it shows A → B, that's a routing failure, not an authorization test. Re-run `python lab_agents.py test A` and confirm the cost route still succeeds.
2. Run `A_TO_C_ASSIGNMENT=$(grant_a2a "$A_PRINCIPAL" "$C_TARGET_SCOPE")`. After propagation, rerun both commands. Expect `EVIDENCE_OK` with no clearance decision for the inspection, and `COST_OK` for cost. Inspect both target traces: each request reaches its intended target once, with **no second hop or fan-out**. Native routing in this two-tool lab is model-directed; `tool_choice="required"` doesn't pin a specific tool. Don't count a wrong target or marker alone as a pass.
3. Inspect role inheritance and A/B/C definitions. C must have no outbound A2A connections attached; B gets no grant on C. For a direct C card/endpoint denial test use a separate same-tenant test principal without grants. If you need to prove **B's runtime** is denied, use only a temporary B test version with a C connection and no C grant, verify the target rejection in a trace, then remove the test version/connection and restore B's routing. A workstation denial on its own doesn't prove B's identity was denied.
4. In the trusted pilot harness, test invalid intent, explicit callback prompts and forged/replayed references with the same Step 5 server checks. Only the trusted route table authorizes a single target. The broker rejects further delegation when the hop budget is exhausted; the tool layer permits only the bound leaf reads and rejects mismatched calls before retrieval. Test that a cost request cannot retrieve inspection details and that C cannot fetch invoices, enumerate units or touch write APIs.

### Scope C's reads and output

| Request routed by A | C's proposed allowlisted read | Expected output |
| --- | --- | --- |
| “What did the driver report for this unit?” | `get_inspection(report_ref)` and `get_triage_policy(policy_version)` | Quote the recorded defect, source/time and documented disposition, or say “no qualified disposition recorded.” Refer to the qualified fleet team under policy; never decide whether the unit can leave or defer a repair. |
| “What is the attachment's recorded rating, and what does the fitment record say?” | `get_equipment_spec(asset_ref)` and `get_approved_fitment(asset_ref, from_unit_ref, to_unit_ref)` | Return approved evidence with revision, configuration and units. Check both units and the asset; missing, stale or conflicting records go to qualified equipment staff. Never infer safe capacity/fitment or authorize a move. |

Move those read contracts from A to C when enabling the specialist; A continues to check the manager's entitlement and route the request, not duplicate the evidence policy. Give C only those record classes in the trusted tool layer, with per-request account, unit, asset and report constraints. Foundry endpoint RBAC isn't a data entitlement. The synthetic code implements only the fixed inspection probe; fitment, data-access enforcement and human escalation integrations are pilot work, not features deployed by these commands.

## If you require an Azure managed identity

**Foundry project managed identity (native connection, conditional for this target).** Foundry documents `ProjectManagedIdentity` / `project-managed-identity` for A2A generally, with an ARM template and the project's managed principal. Inbound Foundry A2A explicitly accepts managed-identity tokens, but the Foundry-to-Foundry outbound instructions specifically select agentic identity for app-only calls; they don't demonstrate the project-MI combo against Foundry. If using this combo, validate it in your environment before relying on it: use the [documented ProjectManagedIdentity body][outgoing] in each caller project, keep the Foundry A2A base URL and `https://ai.azure.com` audience, point each tool version at its new connection and grant each **caller project's actual MI principal** at the other target scope. Use separate projects and distinct principals for an independent two-way test; all agents using that project's MI connection share its authorization. Repeat Step 4, with no agent-identity grants masking the test. Don't infer a supported customer-assigned identity selector from this connection type.

**Customer-assigned Azure MI (direct A2A client, not a prompt-agent setting).** The [inbound contract][incoming] supports a managed identity as the incoming caller. Keep A and B in Foundry; run the calling code in a same-tenant Azure host with MI support, for example Azure Container Apps. Create two user-assigned identities if you need separately authorized callers. Attach each to its own caller app (**Settings > Identity > User assigned > Add**, [Container Apps guide][aca]). Grant the identity's **principal ID** at the intended target agent scope with `grant_a2a`; configure its **client ID** in the caller app as `A2A_MI_CLIENT_ID`. Set `A2A_URL` to B's base path for the A-side app and to A's base path for the B-side app. Run this as a lab probe in each host (e.g., a container startup/one-shot command with ingress disabled); no key or Azure CLI user login in the host. This proves the **Azure workload's MI → target** direction, not that A's native prompt runtime has assumed that identity. To make it part of a Foundry agent's runtime call path, you'd need a separately designed and authenticated broker/tool boundary; do not claim direct UAMI-to-prompt binding.

The probe follows Microsoft's [v1 client example][incoming], substituting an explicit [managed identity credential][mi-sdk]. In the probe image install `a2a-sdk==1.0.2`, `azure-identity==1.25.3` and `httpx==0.28.1`, as in the documented example. Set `A2A_LEAF` to `LEAF_COST DEMO-ORDER` for the A-side host calling B, and to `LEAF_STATUS DEMO-UNIT` for the B-side host calling A.

```python
import asyncio
import os

import httpx
from a2a.client import A2ACardResolver, ClientConfig, create_client
from a2a.helpers import new_text_message
from a2a.types.a2a_pb2 import Role, SendMessageRequest
from azure.identity.aio import ManagedIdentityCredential


async def main():
    async with ManagedIdentityCredential(client_id=os.environ["A2A_MI_CLIENT_ID"]) as cred:
        access = await cred.get_token("https://ai.azure.com/.default")
        async with httpx.AsyncClient(
            headers={"Authorization": f"Bearer {access.token}", "A2A-Version": "1.0"},
            timeout=httpx.Timeout(120.0),
        ) as http:
            resolver = A2ACardResolver(
                httpx_client=http,
                base_url=os.environ["A2A_URL"],
                agent_card_path="agentCard/v1.0",
            )
            card = await resolver.get_agent_card()
            client = await create_client(
                agent=card, client_config=ClientConfig(streaming=False, httpx_client=http)
            )
            try:
                message = new_text_message(os.environ["A2A_LEAF"], role=Role.ROLE_USER)
                async for result in client.send_message(SendMessageRequest(message=message)):
                    print(result)  # Synthetic data only; never print access.token.
            finally:
                await client.close()


if __name__ == "__main__":
    asyncio.run(main())
```

Run the denied/allowed comparison for each MI by granting only one target at a time. A workstation `az login` doesn't validate the managed identity. Hosted Foundry agents are also a different runtime: Microsoft documents inbound hosted A2A only as v1.0 blocking single-turn `SendMessage`, and its outbound hosted example uses Toolbox/MCP (locally executed sample). Don't transpose the prompt tool code, the project infrastructure identity, or the container app's attachable UAMI onto a Foundry-hosted agent. [Hosted agents][hosted] · [A2A authentication][auth]

## Diagnose and clean up

| Signal | Check first |
| --- | --- |
| `401` | Missing/expired token, wrong tenant or audience, or accidental use of an ARM token. Direct card discovery uses the same Entra audience as invocation; no anonymous card on this path. |
| `403` | Identify the failing hop (caller endpoint, card, remote invocation, or ARM connection creation). Check principal **object** ID, target scope, auth mode, role inheritance/propagation and network policy. With Azure MI, some access changes are subject to longer caching, particularly group-based changes; prefer direct assignments for this lab. |
| `404` | Check project and agent names, base vs card path, inbound PATCH, version-specific card URL, and that the endpoint points to the intended agent. Don't use an old Agent Application endpoint or generic `.well-known` route. |
| `429` | Check model deployment limits and Foundry quotas on both sides. Honor `Retry-After` when present; use bounded backoff and fresh requests only when appropriate. Don't create a model-side tool retry loop. |
| `400` / unexpected success | Check v1 JSON-RPC vs v0.3, conflicting version selectors, active agent version and actual tool span. A JSON-RPC error may be inside a successful HTTP response. |

Remove only lab grants that you created (`az role assignment delete --ids` followed by the assignment IDs that still exist: `A_TO_B_ASSIGNMENT`, `B_TO_A_ASSIGNMENT`, and optionally `A_TO_C_ASSIGNMENT`). Delete the lab agents and their lab-only connections; remove any MI probes and detach/delete only their lab UAMIs. If you used an exclusive lab resource group, you can delete it instead after confirming nothing shared is in it and removing grants outside it. Otherwise leave shared projects, model deployments, roles and telemetry alone. Check retention before assuming deletion erases telemetry or conversations immediately: Foundry documents A2A task/context retention of 60 days from the latest write. No tokens or non-synthetic payloads belong in lab logs.

[prompt]: https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent
[incoming]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
[outgoing]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
[auth]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-to-agent-authentication
[configure]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent
[migration]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-agent-applications
[regions]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/limits-quotas-regions
[trace]: https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup
[hosted]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents
[sdk]: https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/ai/azure-ai-projects/samples/agents/tools/sample_agent_to_agent.py
[aca]: https://learn.microsoft.com/en-us/azure/container-apps/managed-identity
[mi-sdk]: https://learn.microsoft.com/en-us/python/api/azure-identity/azure.identity.aio.managedidentitycredential
