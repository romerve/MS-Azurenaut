# 6. Optional: add Inspection & Equipment Evidence

[Guide home](README.md) | **6 of 8** | [← Fleet pilot design](05-fleet-pilot.md) | [Next: Managed identity alternatives →](07-managed-identity-alternatives.md)

**Optional extension.** Complete the [two-agent lab](04-verify-authorization.md) first and read the [pilot boundaries](05-fleet-pilot.md). Reuse the same shell and `lab_agents.py`. If you do not need a third owner or permission boundary, keep two agents and continue to [cleanup](08-troubleshooting-cleanup.md#clean-up-lab-resources).

Keep the customer-facing routes **A → B** for service and cost, and **A → C** for inspection and equipment evidence. C is a leaf: **no outbound A2A tool, no grants on A or B, no dispatch or write operations**. There is no B → C or C → B route. Retire the reverse B → A smoke-test grant after [chapter 4](04-verify-authorization.md) for a strictly acyclic lab; it is not part of the customer flow. If a separate reverse status-only route is needed later, use the narrow trusted boundary in [chapter 5](05-fleet-pilot.md#read-tools-and-routing-at-the-trusted-boundary); never invoke it as a callback.

## Deploy and authorize C

Repeat [chapter 1's project preparation](01-prepare-projects.md) for a third project in the same tenant, with a supported model, the author and tracing access described there, and no inherited consumer grants that invalidate the test. Do not rerun the A/B shell setup or recreate the virtual environment; add the C variables below to the existing shell. A third project is for clearer separation; the target-agent role scope below is still required for the narrow lab grant. Use the same Bash shell and `lab_agents.py` from chapters 1–4. If the lab B → A grant still exists, remove it with `az role assignment delete --ids "$B_TO_A_ASSIGNMENT"`, wait for propagation, and confirm `python lab_agents.py test B` is denied at A again. The runtime identity for A → C is **A's existing Entra Agent ID**, not the third project's managed identity or the tester.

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

## Verify isolation in order

1. Before granting A access to C, run `python lab_agents.py test-evidence A`. The trace should show **A → C authorization denied**; if it shows A → B, that's a routing failure, not an authorization test. Re-run `python lab_agents.py test A` and confirm the cost route still succeeds.
2. Run `A_TO_C_ASSIGNMENT=$(grant_a2a "$A_PRINCIPAL" "$C_TARGET_SCOPE")`. After propagation, rerun both commands. Expect `EVIDENCE_OK` with no clearance decision for the inspection, and `COST_OK` for cost. Inspect both target traces: each request reaches its intended target once, with **no second hop or fan-out**. Native routing in this two-tool lab is model-directed; `tool_choice="required"` doesn't pin a specific tool. Don't count a wrong target or marker alone as a pass.
3. Inspect role inheritance and A/B/C definitions. C must have no outbound A2A connections attached; B gets no grant on C. For a direct C card/endpoint denial test use a separate same-tenant test principal without grants. If you need to prove **B's runtime** is denied, use only a temporary B test version with a C connection and no C grant, verify the target rejection in a trace, then remove the test version/connection and restore B's routing. A workstation denial on its own doesn't prove B's identity was denied.
4. In the trusted pilot harness, test invalid intent, explicit callback prompts and forged/replayed references with the same [chapter 5 server checks](05-fleet-pilot.md#internal-fleet-trial-and-release-gates). Only the trusted route table authorizes a single target. The broker rejects further delegation when the hop budget is exhausted; the tool layer permits only the bound leaf reads and rejects mismatched calls before retrieval. Test that a cost request cannot retrieve inspection details and that C cannot fetch invoices, enumerate units or touch write APIs.

## Scope C's reads and output

| Request routed by A | C's proposed allowlisted read | Expected output |
| --- | --- | --- |
| “What did the driver report for this unit?” | `get_inspection(report_ref)` and `get_triage_policy(policy_version)` | Quote the recorded defect, source/time and documented disposition, or say “no qualified disposition recorded.” Refer to the qualified fleet team under policy; never decide whether the unit can leave or defer a repair. |
| “What is the attachment's recorded rating, and what does the fitment record say?” | `get_equipment_spec(asset_ref)` and `get_approved_fitment(asset_ref, from_unit_ref, to_unit_ref)` | Return approved evidence with revision, configuration and units. Check both units and the asset; missing, stale or conflicting records go to qualified equipment staff. Never infer safe capacity/fitment or authorize a move. |

Move those read contracts from A to C when enabling the specialist; A continues to check the manager's entitlement and route the request, not duplicate the evidence policy. Give C only those record classes in the trusted tool layer, with per-request account, unit, asset and report constraints. Foundry endpoint RBAC isn't a data entitlement. The synthetic code implements only the fixed inspection probe; fitment, data-access enforcement and human escalation integrations are pilot work, not features deployed by these commands.

---

[← Previous: Fleet pilot design](05-fleet-pilot.md) | [All chapters](README.md#chapters) | [Next: Managed identity alternatives →](07-managed-identity-alternatives.md)
