# Adoption Path

**Status:** Non-normative. Nothing here is required for conformance.

Start with one route that matters, not the whole organization. Coding agents are a good first choice because they fetch data on their own.

1. **See it.** Send the route through a gateway and reach Level 1. Cost and usage reporting gives teams a reason to join.
2. **Close the side doors.** Move credentials to the gateway and block direct calls. This completes Level 2.
3. **Label one source.** Pick a governed dataset and carry its label through to the decision.
4. **Run in shadow mode.** Log what would have been blocked, without blocking, and fix the false alarms.
5. **Enforce and record.** Turn on blocking, approvals and decision records, then run the [tests](./TESTS.md) for Levels 3 and 4.

## Choosing a gateway

The framework does not recommend a product. Most gateways handle routing, cost and usage. Before choosing one, check whether it can:

- Accept labels alongside the content and use them in a policy decision
- Call a detector that runs inside your perimeter
- Refuse requests when the policy service is down
- Hold a request for approval
- Export a record of each decision, including refusals

## What to keep in mind

- **The gateway becomes a high-value target.** It holds provider credentials. Isolate it, pin its dependencies and limit who can administer it.
- **A slow gateway gets bypassed.** Give it an owner, an uptime target and a quick way to add new models.
