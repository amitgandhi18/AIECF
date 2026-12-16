# Egress Decision Record v0.1

The decision record is the evidence behind Level 4. It answers five questions: what data, for what purpose, to whom, what was decided, and on whose authority.

Machine-readable definition: [schema/egress-decision-record.schema.json](./schema/egress-decision-record.schema.json).

## Fields

| Field | Required | Meaning |
|---|---|---|
| `record_id`, `decided_at` | Yes | Unique ID and time of the decision |
| `caller`, `route` | Yes | Who or what made the request, and by which path |
| `purpose` | Yes | Declared use, matched against the label's authorized use |
| `recipient` | Yes | Provider, model, region, and a reference to the agreed terms (`null` if there are none) |
| `context` | Yes | Labels of the data involved, plus whether any was unlabeled |
| `checks` | Yes | Each label check or detector run, with its result. Detector runs also need a name and version |
| `decision` | Yes | `allow`, `allow_transformed`, `hold` or `deny` |
| `policy_version`, `reasons` | Yes | The rules applied and which ones decided the outcome |
| `content_digest` | Yes | Keyed hash of the content as sent, or as proposed if not sent |
| `transformations` | If `allow_transformed` | Redaction or substitution applied, by category |
| `approval` | If any | Approver, scope and end date |

## Decisions

- `allow`: sent unchanged.
- `allow_transformed`: sent after redaction or substitution.
- `hold`: not sent; waiting for an approver. The later decision gets its own record.
- `deny`: not sent.

## Rules

- **No content in the record.** The schema rejects unknown fields outside `labels`, but it cannot tell whether free text such as `reasons` contains content. Generate reasons from policy rules, not from the prompt.
- **Use a keyed hash.** A plain hash of short or predictable text can be reversed by guessing. Keep the key separate from the records.
- **Protect the store.** Requirement A-4 needs changes to be detectable. The method, such as signing, hash chaining or append-only storage, is up to the implementer.

## Labels

Entries under `context.labels` use the required fields of [SCOPE v0.1](https://github.com/amitgandhi18/scope/blob/main/SPEC.md). SCOPE's optional fields are accepted too. If you use another label format, map its fields to these names.

## Examples

All values are synthetic.

| File | Shows |
|---|---|
| [allow-transformed.json](./examples/allow-transformed.json) | Restricted data sent after redaction, with an approval |
| [hold.json](./examples/hold.json) | Unlabeled content flagged by a detector and held for review |
| [deny.json](./examples/deny.json) | Restricted data refused because the purpose is not authorized and no terms are in place |
