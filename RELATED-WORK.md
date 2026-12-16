# Related Work

The framework builds on existing work and does not replace it. Reviewed in December 2026; drafts listed here may have changed since.

| Work | What it provides | How this framework relates |
|---|---|---|
| [SCOPE v0.1](https://github.com/amitgandhi18/scope) | Label format for context given to AI | Optional input at Level 3; same author |
| [CSA AI Controls Matrix v1.1](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1) | 247 control objectives for AI systems | Adds tests for one area: data leaving for a model. A control mapping is planned |
| [AuthZEN Access Request and Approval Profile](https://openid.github.io/authzen/authzen-access-request-approval-profile-1_0.html) | Draft interface for requesting access after a denial | Suggested for approvals at Level 4 |
| [Enforcement Attestation Receipts](https://www.ietf.org/archive/id/draft-chueayen-attestation-receipts-00.html) | Individual Internet-Draft for a signed receipt of a gateway decision (version 00 reviewed; later versions exist) | Could sign a record. Version 00 has no fields for labels, purpose or approval |
| [Enterprise LLM gateway paper](https://arxiv.org/pdf/2610.35509) | Design and lessons from one large deployment | Supports shadow-mode rollout and treating detection as partial |

Know of something that belongs here, or that already covers this ground? Please open an issue.
