# Self-Assessment

Answer for one route at a time, such as coding agents to one provider. Your indicative level is the highest one where every answer, at that level and below, is Yes. Only the [tests](./TESTS.md) support a formal claim.

**Route:**
**Date:**
**Completed by:**

| Level | Question | Evidence to look for | Yes / Partly / No |
|---|---|---|---|
| 1 | Can you name the caller, use case and model for any request? | Gateway log | |
| 1 | Do you know which AI traffic bypasses the gateway? | Route inventory | |
| 1 | Are prompts kept out of logs by default? | Log settings | |
| 2 | Does a direct call to a provider fail? | Blocked test call | |
| 2 | Are provider keys held only by the gateway? | Key inventory | |
| 2 | Does every exemption have an owner and an end date? | Exemption list | |
| 3 | Does data keep its source label until the decision? | Traced test record | |
| 3 | Do decisions depend on purpose and recipient, not only content? | Policy rules | |
| 3 | Do you know how often your detector misses? | Test results | |
| 4 | Does every decision, including refusals, leave a record? | Sample records | |
| 4 | Is each approval limited to specific content, purpose, recipient and time? | Approval sample | |
| 4 | Can an outsider explain a decision from its record and the policy it names? | Reviewer exercise | |

**Indicative level:**

**Follow-up question:** for your first No, is the obstacle cost, technology, ownership, or not knowing what data is in the request?

If you are willing to share your answers without naming your organization, please open an issue. Leave out anything confidential.
