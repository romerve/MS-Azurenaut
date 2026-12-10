# 2. Create both agents, then enable inbound A2A

[Guide home](README.md) | **2 of 8** | [← Prepare projects](01-prepare-projects.md) | [Next: Connect the agents →](03-connect-agents.md)

**Prerequisite:** Complete [chapter 1](01-prepare-projects.md) and continue in the same lab shell and working directory.

## Save the agent script

Save the following as `lab_agents.py`. It first creates both agents without tools, so both identities and endpoints exist before the connections are wired. Later, the same script creates a new tool-enabled version of each. Run it only against freshly named lab agents. The optional C configuration isn't used unless you run [chapter 6](06-add-evidence-specialist.md). `AzureCliCredential` is the **author/tester** credential, not the identity the A2A connection uses.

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

## Create the agents and inspect their cards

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

## Check endpoint version routing

**Publish/version selection:** Open each agent in Foundry and expand **Publish** to inspect endpoint and routing configuration. For new-model agents the endpoint is already live; no separate Agent Application or Teams/M365 publish is required. Leave **Always use latest** enabled during this lab, or after [chapter 3](03-connect-agents.md) select the tool-enabled version via the version-selector arrow. Check `agent_endpoint` with `agent_details` if routing looks wrong and keep the standard Foundry Azure RBAC endpoint scheme (`AzureRbac` or its `Entra` alias), not Agent Blueprint delegated auth. Pinning controls the default version, not authorization to older versions. At this time inbound A2A and agent-card setup require API/SDK, not the portal. [Endpoint configuration][configure]

**Before continuing:** Both agents must expose the expected v1.0 cards and distinct `instance_identity.principal_id` values. Keep `lab_agents.py` and the shell functions available.

---

[← Previous: Prepare projects](01-prepare-projects.md) | [All chapters](README.md#chapters) | [Next: Connect the agents →](03-connect-agents.md)

[prompt]: https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent
[outgoing]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
[sdk]: https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/ai/azure-ai-projects/samples/agents/tools/sample_agent_to_agent.py
[incoming]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
[migration]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-agent-applications
[configure]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent
