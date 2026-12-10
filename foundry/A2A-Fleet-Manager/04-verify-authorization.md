# 4. Verify authorization and both directions independently

[Guide home](README.md) | **4 of 8** | [← Connect the agents](03-connect-agents.md) | [Next: Design a fleet pilot →](05-fleet-pilot.md)

**Prerequisite:** Complete [chapter 3](03-connect-agents.md). Keep the same shell, both connections, tracing, and `lab_agents.py`. Start without either runtime role grant.

## Run the authorization sequence

1. **Denied baseline.** Before either runtime grant exists, run `python lab_agents.py test A` and `python lab_agents.py test B` separately. The author can start both agents, but the remote tool should fail authorization. The client may show an exception, an error item or a synthesized failure; inspect the A2A tool trace. A rejection at the source endpoint isn't this test. Separately, try the authenticated card GET using an unprivileged same-tenant test principal and verify rejection; a GET with no token should also fail. These two controls don't prove the runtime identity.
2. **Grant only A → B.** Run `A_TO_B_ASSIGNMENT=$(grant_a2a "$A_PRINCIPAL" "$B_TARGET_SCOPE")`. Allow up to 10 minutes for ordinary RBAC propagation and retry with a new request. `python lab_agents.py test A` should yield `COST_OK` and the USD 1,100 breakdown in [chapter 5](05-fleet-pilot.md#synthetic-example-why-did-this-service-order-cost-usd-1100). `python lab_agents.py test B` should still fail at its remote tool. If both work, inspect broader or inherited grants in Azure IAM and the connection auth type; don't claim isolation.
3. **Grant B → A.** Run `B_TO_A_ASSIGNMENT=$(grant_a2a "$B_PRINCIPAL" "$A_TARGET_SCOPE")` and repeat both tests after propagation. B should now yield `OPS_OK` and the recorded service-bay status; A should still pass. B's smoke request is started independently by the tester, never as part of the cost request. Keep both assignment IDs for [cleanup](08-troubleshooting-cleanup.md#clean-up-lab-resources). For a second negative after success, remove **only** the B → A lab grant, wait for propagation, and check that only B → A fails. Restore only if keeping the lab.
4. **Collect proof.** Record the source response ID, UTC timestamp, agent versions, expected marker, the A2A tool call/result or authorization error span, and the target-side invocation with its leaf intent and no outbound A2A span. In **Traces** inspect both projects; use trace/request/context IDs if exposed and correlate by time, agent/version and the synthetic message otherwise. Don't assume cross-project trace IDs are joined or that a span exposes the caller object ID. If no caller ID is logged, the one-grant-at-a-time experiment plus the connection auth mode and RBAC assignment are the evidence. Final text alone is not proof.

## Check the one-hop boundary

The two entry requests use `tool_choice="required"` on their **outer Responses** calls only. The remote messages carry only leaf intents and do not request a tool. No request should produce a nested callback. Prompt routing is not a hard security bound; if traces contain repeated/nested calls, stop rather than accepting the lab as passed. For production where recursion must be impossible, enforce one-hop/intent routing in deterministic code or put leaf operations on endpoints without outbound tools. Never carry this lab's prompt-only guard over as a security control.

**Lab checkpoint:** The denied baseline, A-only grant, and two-grant tests must demonstrate the expected direction-specific behavior in traces. Save the evidence and assignment IDs; do not treat successful response text as sufficient.

The two-agent synthetic lab ends here. Continue to [pilot design](05-fleet-pilot.md) before introducing fleet data, optionally [add the evidence specialist](06-add-evidence-specialist.md), or go directly to [cleanup](08-troubleshooting-cleanup.md#clean-up-lab-resources).

---

[← Previous: Connect the agents](03-connect-agents.md) | [All chapters](README.md#chapters) | [Next: Design a fleet pilot →](05-fleet-pilot.md)
