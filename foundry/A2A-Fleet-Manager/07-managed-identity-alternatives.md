# 7. If you require an Azure managed identity

[Guide home](README.md) | **7 of 8** | [← Optional evidence specialist](06-add-evidence-specialist.md) | [Next: Troubleshooting and cleanup →](08-troubleshooting-cleanup.md)

**Alternative identity paths, not a required lab step.** The primary walkthrough uses each agent's Foundry-issued `instance_identity` with `AgenticIdentityToken`. Do not mix its grants with a managed-identity test. The alternatives below reuse the target endpoints from [chapter 2](02-create-agents.md) and the grant helper from [chapter 3](03-connect-agents.md).

## Foundry project managed identity

**Foundry project managed identity (native connection, conditional for this target).** Foundry documents `ProjectManagedIdentity` / `project-managed-identity` for A2A generally, with an ARM template and the project's managed principal. Inbound Foundry A2A explicitly accepts managed-identity tokens, but the Foundry-to-Foundry outbound instructions specifically select agentic identity for app-only calls; they don't demonstrate the project-MI combo against Foundry. If using this combo, validate it in your environment before relying on it: use the [documented ProjectManagedIdentity body][outgoing] in each caller project, keep the Foundry A2A base URL and `https://ai.azure.com` audience, point each tool version at its new connection and grant each **caller project's actual MI principal** at the other target scope. Use separate projects and distinct principals for an independent two-way test; all agents using that project's MI connection share its authorization. Repeat [chapter 4's authorization sequence](04-verify-authorization.md#run-the-authorization-sequence), with no agent-identity grants masking the test. Don't infer a supported customer-assigned identity selector from this connection type.

## Customer-assigned Azure managed identity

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

---

[← Previous: Optional evidence specialist](06-add-evidence-specialist.md) | [All chapters](README.md#chapters) | [Next: Troubleshooting and cleanup →](08-troubleshooting-cleanup.md)

[outgoing]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
[incoming]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
[aca]: https://learn.microsoft.com/en-us/azure/container-apps/managed-identity
[mi-sdk]: https://learn.microsoft.com/en-us/python/api/azure-identity/azure.identity.aio.managedidentitycredential
[hosted]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents
[auth]: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-to-agent-authentication
