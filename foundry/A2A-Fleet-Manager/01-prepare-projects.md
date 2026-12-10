# 1. Prepare two lab projects

[Guide home](README.md) | **1 of 8** | [Next: Create the agents →](02-create-agents.md)

**Synthetic lab only.** Use fictional records throughout. This guide does not deploy resources until you run its commands.

Use a single Entra tenant, an Azure subscription, and two new-model Foundry projects in the same supported region for this lab. They can share a Foundry account; use separate projects to make the two directions and inherited RBAC easier to inspect. Agent-level RBAC also makes a same-project setup possible; project-level grants in a shared project are not isolation between agents. Use lab-only resources with network access from your tester and between the Foundry service and the targets. Don't open access on an existing protected project to make the lab work.

- Follow the [prompt agent quickstart][prompt]. In each project, use **Manage > Project details** to copy the Resource ID, and **Build > Models** to find or deploy a tool-capable model supported in that project. Use deployment names, not catalog labels. Check the [regional/tool/model matrix and quotas][regions] before deploying; availability varies by region, model and subscription capacity. Use a region in the intersection rather than assuming availability from a region name.
- The author needs **Foundry User** on both projects for agents and **Foundry Project Manager** on the source projects for connections. The person creating role assignments also needs `Microsoft.Authorization/roleAssignments/write` at the relevant scope. A consumer-only tester needs **Foundry Agent Consumer** on whichever endpoint they personally invoke. Use a separate, unprivileged test identity for denied control tests.
- In both projects, enable trace capture before testing: **Build > Agents > Traces > Connect**, then create or connect Application Insights per [tracing setup][trace]. Use only synthetic inputs; the lab incurs model and potentially monitoring charges if you run it.
- The `a2a` tool and wire protocol **1.0** are GA; **0.3** / `a2a_preview` remains preview and is the inbound default when the wire version isn't selected. Use v1.0, JSON-RPC, text, and blocking calls. Foundry inbound A2A v1.0 does not support SSE, file payloads, HTTP+JSON or gRPC. `api-version=v1` on the Foundry data plane is separate from wire `A2A-Version: 1.0`; the documented ARM connection example still uses `2025-04-01-preview`. [Inbound][incoming] · [Outbound][outgoing]

## Set up the lab shell

Use Azure CLI, `curl`, `jq`, and Python in a dedicated lab shell. Replace the placeholders below with your own lab values. No `azd` extension or classic workflow builder is required. Run the CLI and Python on a signed-in workstation, not in the agents.

**Keep this shell and its working directory for chapters 1–4 and the optional specialist chapter.** Later commands reuse exported variables, shell functions, assignment IDs, the virtual environment, and the `lab_agents.py` file you will save in chapter 2. Use a dedicated local lab directory, not a shared working directory.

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

**Before continuing:** Both lab projects, model deployment names, author permissions, and tracing must be ready. Keep the dedicated shell open.

---

[← Previous: Guide home](README.md) | [All chapters](README.md#chapters) | [Next: Create the agents →](02-create-agents.md)

[prompt]: https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent
[regions]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/limits-quotas-regions
[trace]: https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup
[incoming]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
[outgoing]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
