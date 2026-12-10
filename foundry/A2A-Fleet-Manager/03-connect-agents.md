# 3. Create two outbound connections and wire the tools

[Guide home](README.md) | **3 of 8** | [← Create the agents](02-create-agents.md) | [Next: Verify authorization →](04-verify-authorization.md)

**Prerequisite:** Complete [chapter 2](02-create-agents.md). Continue in the same shell with both agent principal IDs available. Do not grant the runtime roles yet; chapter 4 starts with denied-baseline tests.

## Create the caller-owned connections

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

## Understand the grant directions

| Direction | Connection lives in | Runtime principal (object ID) | Grant scope |
| --- | --- | --- | --- |
| A → B | A | `A_PRINCIPAL` | `B_TARGET_SCOPE` |
| B → A | B | `B_PRINCIPAL` | `A_TARGET_SCOPE` |

Grant the **Foundry Agent Consumer** role at the target agent scope as above, following the one-grant-at-a-time sequence in [chapter 4](04-verify-authorization.md). Project scope is documented but grants access to every agent endpoint in that project. Do not assign the reverse pairing or use `client_id` as the RBAC assignee. The app-only connection audience is `https://ai.azure.com`; a direct caller using Azure Identity requests **`https://ai.azure.com/.default`**. ARM tokens are only for creating the connection, not invoking agents. [Inbound RBAC][incoming] · [Outbound connection][outgoing]

**Before continuing:** Each agent must route to its tool-enabled version, with a connection in its own project targeting the other agent's base URL. The `grant_a2a` function is defined but has not yet been called.

---

[← Previous: Create the agents](02-create-agents.md) | [All chapters](README.md#chapters) | [Next: Verify authorization →](04-verify-authorization.md)

[incoming]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
[outgoing]: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
