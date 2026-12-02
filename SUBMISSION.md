# NovaMart Multi-Agent Customer Support — Project Submission

**Udacity — Future AWS Agent Engineer | Project 3: Enterprise Multi-Agent Architecture with Amazon Bedrock AgentCore**

---

## 1. Results

**Automated test suite: 120 / 120 (100%)** — `python tests/test_agent.py all`

| Task | Area | Score |
|---|---|---|
| Task 2 | Multi-agent graph (5 agents, routing, parallel RAG) | 40 / 40 |
| Task 3 | Bedrock Guardrail + AgentCore Runtime deployment | 20 / 20 |
| Task 4 | AgentCore Memory (SESSION_SUMMARY, 7-day retention) | 15 / 15 |
| Task 5 | Three Bedrock Knowledge Bases (S3 Vectors) | 25 / 25 |
| Task 6 | Observability (CloudWatch Logs + X-Ray, 100% sampling) | 20 / 20 |
| **Total** | | **120 / 120** |

### Required evidence

All screenshots are in the [`Evidences/`](Evidences/) folder.

| Deliverable | File |
|---|---|
| All tests passed — 120 points | [`Evidences/tests-120-part1.png`](Evidences/tests-120-part1.png), [`Evidences/tests-120-part2.png`](Evidences/tests-120-part2.png) |
| `python src/agent_orchestrator.py test` — the 3 scenarios passing | [`Evidences/test-run-part1.png`](Evidences/test-run-part1.png) to [`Evidences/test-run-part10.png`](Evidences/test-run-part10.png) · Full log: [`Evidences/test-run-output.txt`](Evidences/test-run-output.txt) |
| X-Ray Service Map (Trace Map) after that same test run | [`Evidences/xray-service-map.png`](Evidences/xray-service-map.png) |

#### `python src/agent_orchestrator.py test` — results

| Scenario | Query | Agents called (in order) | Result | X-Ray trace | Screenshots |
|---|---|---|---|---|---|
| 1 — Return request (CUST-001, Premium) | *I want to return my wireless headphones from order ORD-27176* | Inventory → Refund → Communication | **Approved** — 12 days ≤ 60-day Premium window, reference `RET-27176-22A719`, refund $149.99 | `1-6b0f5aaa-7eac77150717ca1f0ed413db` | part1 – part3 |
| 2 — Policy question (CUST-002) | *What is the return policy for premium customers?* | Policy (3 KB retrievers in parallel, 8.5 s) → Communication | **60-day return window** for Premium, with eligible/ineligible items and process | `1-6b0f5acf-20dbc0a91103045898878519` | part3 – part8 |
| 3 — Calculation (CUST-003) | *How much would 5 items at $29.99 be with a 10% discount?* | Communication | **$134.96** (5 × 29.99 = 149.95; × 0.90 = 134.955 → 134.96) | `1-6b0f5aef-5366f1cd3eb828d8c749fcf6` | part9 – part10 |

Each scenario starts with `initialize_session`, calls one tool at a time, and every worker writes its result to the DynamoDB WorkflowState with an increasing `version`. The Service Map screenshot was taken right after this run (it includes the three traces above).

![Test run — part 1: scenario 1, Inventory and Refund agents](Evidences/test-run-part1.png)
![Test run — part 2: scenario 1, refund approved and Communication agent](Evidences/test-run-part2.png)
![Test run — part 3: scenario 1 response and trace, scenario 2 start](Evidences/test-run-part3.png)
![Test run — part 4: scenario 2, parallel retrieval start](Evidences/test-run-part4.png)
![Test run — part 5: scenario 2, parallel retrieval end](Evidences/test-run-part5.png)
![Test run — part 6: scenario 2, sub-agent results and synthesis](Evidences/test-run-part6.png)
![Test run — part 7: scenario 2, Communication agent](Evidences/test-run-part7.png)
![Test run — part 8: scenario 2 response](Evidences/test-run-part8.png)
![Test run — part 9: scenario 3, calculation](Evidences/test-run-part9.png)
![Test run — part 10: scenario 3 trace](Evidences/test-run-part10.png)

#### Tests and Service Map

![All tests passed (part 1)](Evidences/tests-120-part1.png)
![All tests passed (part 2)](Evidences/tests-120-part2.png)
![X-Ray Service Map](Evidences/xray-service-map.png)

The Service Map shows `NovaMart-Orchestrator` connected to the four worker agents (`InventoryAgent`, `RefundAgent`, `PolicyAgent`, `CommunicationAgent`) and to the three Knowledge Base nodes (`KnowledgeBase:returns`, `KnowledgeBase:shipping`, `KnowledgeBase:warranty`).

### Deliverables checklist

| Deliverable | Where |
|---|---|
| Completed `src/agent_orchestrator.py` (Tasks 2, 3, 4, 6) | [`src/agent_orchestrator.py`](src/agent_orchestrator.py) |
| Three Bedrock Knowledge Bases, synced (Task 5) | Verified by `tests/test_agent.py task5`; IDs in `.env` |
| Populated `.env` (KB IDs, AgentCore Runtime ARN, guardrail ID + numbered version) | [`.env`](.env) — contains resource IDs only, no credentials |
| `python src/agent_orchestrator.py test` screenshots | [`Evidences/test-run-part1.png`](Evidences/test-run-part1.png) … [`test-run-part10.png`](Evidences/test-run-part10.png), log [`Evidences/test-run-output.txt`](Evidences/test-run-output.txt) |
| X-Ray Service Map screenshot | [`Evidences/xray-service-map.png`](Evidences/xray-service-map.png) |
| 120-point test run screenshot | [`Evidences/tests-120-part1.png`](Evidences/tests-120-part1.png), [`Evidences/tests-120-part2.png`](Evidences/tests-120-part2.png) |

---

## 2. Design decisions and issues found during testing

These are the decisions that go beyond the TODOs, and the real issues found while testing — each one with its root cause and fix.

### Correctness and safety by design
1. **Numbers are computed in code, not by the LLM.** `check_order_status` returns `days_since_order`, and `initiate_refund` computes the refund amount (`price × quantity`). Date arithmetic and money should never depend on model reasoning.
2. **Defense in depth for refunds.** The RefundAgent decides, but `initiate_refund` re-checks eligibility in code before writing (order must be `delivered` and inside the tier's window from a single `RETURN_WINDOW_DAYS` constant). The DynamoDB update uses `ConditionExpression` (`#s = :delivered`, since `status` is a reserved word), and a second call for the same order returns the existing return reference (idempotent).
3. **Routing rule 2 is also enforced in code.** `route_to_refund_agent` refuses to run until the InventoryAgent has written its findings. The RefundAgent is only called when the customer actually asks for a return or refund, so a plain status question can never trigger a return.
4. **Data minimisation.** `get_customer_tier` does not return email or contact details — no agent needs them.
5. **Agents report facts in the third person.** Only the CommunicationAgent addresses the customer; the other agents write internal reports, which keeps the final reply coherent.
6. **Fail fast on deployment.** `configure_runtime()` silently skips empty values, so `deploy_to_agentcore_runtime()` raises if any runtime setting (KB ID, guardrail…) is missing instead of deploying an incomplete runtime.

### Issues found and fixed
| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | In chat, a policy question got *"I don't have the policy details"* and the log showed `WorkflowState version conflict` | Haiku requested `route_to_policy_agent` and `route_to_communication_agent` in the same turn and Strands runs tool calls **concurrently by default**, so the CommunicationAgent read the state before the PolicyAgent wrote it. Optimistic locking protected the data, but not the order. | `tool_executor=SequentialToolExecutor()` on the Orchestrator + a prompt rule to call one tool at a time. Worker-level parallelism (the three retrievers) is unchanged. |
| 2 | Routing tools occasionally reported "session not initialized" right after `initialize_session` | Same concurrency issue; reads were also eventually consistent | Fixed by #1; `_read_workflow_state` now uses `ConsistentRead=True` as well |
| 3 | On the deployed runtime, the math scenario was blocked by the guardrail after two other customers' requests — although `apply_guardrail` allowed the same text | The agent graph is built once and reused for every customer, so the Orchestrator accumulated **all previous customers' conversations**, and the guardrail evaluates the whole conversation. This was also a privacy and cost issue. | A Strands `BeforeInvocationEvent` hook clears the Orchestrator history before every request; workers and retrievers also start each call with an empty history. Session context lives in the DynamoDB WorkflowState. Verified with the same three-request sequence on the redeployed runtime. |
| 4 | Risk of the math scenario being treated as a pricing negotiation | Topic filters are semantic | The `pricing negotiations` definition explicitly excludes arithmetic on a stated price and discount, on the STANDARD tier. Verified with a 9-case `apply_guardrail` matrix: math question and answer allowed; negotiation, competitor and legal-threat requests blocked by `topicPolicy`; credit card blocked and email anonymized by `sensitiveInformationPolicy`. |

### Known limitations
- Return windows are counted from the **order date** (as the seed data defines its cases); the written policy says "from delivery", but only an estimated delivery date is stored.
- AgentCore Memory is provisioned and configured as required, but the agents do not read or write it yet; per-session state is handled by the WorkflowState.
- The seeded policy documents contradict each other on the Standard electronics warranty (1 year in `customer_tiers.txt`, 2 years in `warranty_policy.txt`).
- With the per-request history reset, chat follow-up questions do not carry the Orchestrator's previous turn (the WorkflowState and Memory are the intended places for that context).
- The Orchestrator sometimes writes short narration between tool calls; the customer-facing reply is always taken from the CommunicationAgent's result in the WorkflowState.
