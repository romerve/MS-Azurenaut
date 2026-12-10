# 8. Diagnose and clean up

[Guide home](README.md) | **8 of 8** | [← Managed identity alternatives](07-managed-identity-alternatives.md)

Use this reference from any chapter. Cleanup applies only to resources and grants you created; the optional chapters are not prerequisites.

## Diagnose failures

| Signal | Check first |
| --- | --- |
| `401` | Missing/expired token, wrong tenant or audience, or accidental use of an ARM token. Direct card discovery uses the same Entra audience as invocation; no anonymous card on this path. |
| `403` | Identify the failing hop (caller endpoint, card, remote invocation, or ARM connection creation). Check principal **object** ID, target scope, auth mode, role inheritance/propagation and network policy. With Azure MI, some access changes are subject to longer caching, particularly group-based changes; prefer direct assignments for this lab. |
| `404` | Check project and agent names, base vs card path, inbound PATCH, version-specific card URL, and that the endpoint points to the intended agent. Don't use an old Agent Application endpoint or generic `.well-known` route. |
| `429` | Check model deployment limits and Foundry quotas on both sides. Honor `Retry-After` when present; use bounded backoff and fresh requests only when appropriate. Don't create a model-side tool retry loop. |
| `400` / unexpected success | Check v1 JSON-RPC vs v0.3, conflicting version selectors, active agent version and actual tool span. A JSON-RPC error may be inside a successful HTTP response. |

Return to [endpoint and card setup](02-create-agents.md), [connection and grant scopes](03-connect-agents.md), or [the verification sequence](04-verify-authorization.md) for the corresponding checks.

## Clean up lab resources

Remove only lab grants that you created (`az role assignment delete --ids` followed by the assignment IDs that still exist: `A_TO_B_ASSIGNMENT`, `B_TO_A_ASSIGNMENT`, and optionally `A_TO_C_ASSIGNMENT`). Delete the lab agents and their lab-only connections; remove any MI probes and detach/delete only their lab UAMIs. If you used an exclusive lab resource group, you can delete it instead after confirming nothing shared is in it and removing grants outside it. Otherwise leave shared projects, model deployments, roles and telemetry alone. Check retention before assuming deletion erases telemetry or conversations immediately: Foundry documents A2A task/context retention of 60 days from the latest write. No tokens or non-synthetic payloads belong in lab logs.

---

[← Previous: Managed identity alternatives](07-managed-identity-alternatives.md) | [All chapters](README.md#chapters) | [Return to guide home](README.md)
