# AI Egress Conformance Framework

### Prove what data left for a third-party AI model, who received it, and why it was allowed

This is an open, vendor-neutral framework for organizations that route AI traffic through their own gateway. It defines four conformance levels. Each level is claimed by passing tests, not by describing intentions.

A written rule against putting sensitive data in prompts is not a control. If nothing at the point of exit checks the request, compliance depends on each person remembering the rule. Agents make this harder: they read files, run queries and call tools on their own, and the results go to the model as context.

## The four levels

| Level | Claim |
|---|---|
| 1. Visible | We know who sends what to which model, and what it costs |
| 2. Enforced | Governed traffic cannot go around the gateway |
| 3. Data-aware | The gateway knows what data it carries and decides on that basis |
| 4. Accountable | Every decision can be explained later from its record |

Levels are cumulative and claimed per route. An organization can be at Level 4 for coding agents and Level 1 everywhere else.

## Start here

| If you want to | Read |
|---|---|
| Find your current level in about 10 minutes | [SELF-ASSESSMENT.md](./SELF-ASSESSMENT.md) |
| See the requirements | [FRAMEWORK.md](./FRAMEWORK.md) |
| Check that a level is met | [TESTS.md](./TESTS.md) |
| Record egress decisions | [DECISION-RECORD.md](./DECISION-RECORD.md) and the [JSON Schema](./schema/egress-decision-record.schema.json) |
| Plan a rollout | [ADOPTION.md](./ADOPTION.md) |
| See how this relates to other standards | [RELATED-WORK.md](./RELATED-WORK.md) |

## Design principles

1. **Contract, not product.** The framework says what must be true and how to test it. Architecture is left to the implementer.
2. **Known labels before guesses.** Use what the source system already knows about the data. Use a detection model for the rest.
3. **Decide on use, not only content.** The same record may be acceptable for one purpose and recipient and not for another.
4. **Narrow, tested claims.** A claim names its level, the routes it covers, its date and its exemptions.
5. **Evidence must not become a second leak.** Records describe the data and never contain it.

## Status

Early draft (v0.1), published for feedback. No organization has adopted or tested it yet. Breaking changes are expected before v1.0.

Passing the tests does not mean nothing leaks, and it does not establish compliance with any law or contract. See [Limits](./FRAMEWORK.md#8-limits).

## Relationship to SCOPE

[SCOPE](https://github.com/amitgandhi18/scope) (Schema for Context Origin, Provenance & Expiration) is a label format for context given to AI, by the same author. SCOPE describes the data and leaves enforcement out of scope. This framework covers the enforcement side: what a gateway must do with labels, and how to show that it does.

Neither depends on the other. Any label format that carries source, classification, authorized use and issuer can meet Level 3.

## Contributing

Reports from people who have tried the self-assessment or the tests are the most useful contribution. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Author

Amit Gandhi, December 2026.

## License

[MIT](./LICENSE)
