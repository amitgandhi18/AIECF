# AI Egress Conformance Framework v0.1

**Status:** Draft
**Author:** Amit Gandhi
**Date:** December 2026

## 1. Purpose

This framework lets an organization prove what data left for a third-party AI model, who received it, and why it was allowed.

A contract with the provider does not do this alone. It sets what the provider may do with data it receives. It does not tell the organization which data was sent, or whether that use was approved.

## 2. Scope

The framework covers requests from an organization's people, applications and agents to AI models run by third parties. It applies to any gateway product, bought or built.

It does not cover:

- Model quality or prompt injection.
- AI features embedded in a vendor's software. Those calls leave from the vendor's servers, so the gateway never sees them.

## 3. Terminology

- **Route**: a path from a group of callers to a model, such as coding agents to one provider.
- **Governed route**: a route for which the organization claims Level 2 or higher.
- **Label**: metadata stating where data came from and how it may be used.
- **Detector**: any rule or model that inspects content.
- **Decision record**: the stored evidence of one egress decision. See [DECISION-RECORD.md](./DECISION-RECORD.md).

**MUST** and **MUST NOT** mark requirements for a level. **SHOULD** marks a strong recommendation. **MAY** marks something permitted.

## 4. Reference architecture (non-normative)

The best place to learn what data is sensitive is its source, and the best place to stop it is the exit. The framework connects the two with a label.

```mermaid
flowchart TB
  subgraph org["Inside the organization"]
    src["Data sources<br/>Label attached here"] --> agent["Agent or application<br/>Keeps the label attached"]
    agent -->|every request| gw["AI gateway<br/>Decides on label, purpose and recipient"]
    gw <-->|unlabeled content| insp["Local inspection<br/>Rules and a small model"]
    gw <-->|held requests| appr["Approver<br/>Sets scope and end date"]
    gw -->|every decision| rec["Decision record<br/>Without the content"]
  end
  gw -->|allowed content only| model["Third-party model"]
```

Once data becomes prompt text, the gateway can only guess what it was. A name may be easy to detect; a diagnosis and a date that identify someone together are not. A label attached at the source removes most of that guesswork.

## 5. Conformance levels

Levels are cumulative and claimed per route.

### 5.1 Level 1: Visible

*We know who sends what to which model, and what it costs.*

- **V-1** Each request MUST be attributed to a caller, a use case, a provider and a model.
- **V-2** The gateway MUST record token use, cost, latency and outcome.
- **V-3** The organization MUST keep an inventory of known routes, including those that bypass the gateway.
- **V-4** Logs MUST hold metadata only by default. Capturing content MUST need separate approval and a retention limit.

### 5.2 Level 2: Enforced

*Governed traffic cannot go around the gateway.*

- **E-1** Managed networks and devices MUST block direct connections to the model providers in the inventory.
- **E-2** Provider credentials MUST be held by the gateway, not by callers.
- **E-3** If the policy service is unavailable, governed routes MUST refuse the request.
- **E-4** Each exemption MUST have an owner, a reason and an end date.

### 5.3 Level 3: Data-aware

*The gateway knows what data it carries and decides on that basis.*

- **D-1** Data from governed sources MUST be labeled when it leaves the source, before it becomes prompt text.
- **D-2** Labels MUST reach the gateway with the content they describe. Summaries and extracts MUST keep the strictest label of their inputs unless an approved rule lowers it.
- **D-3** The decision MUST consider the label, the purpose, and the recipient's terms.
- **D-4** Unlabeled content MUST be inspected inside the organization's perimeter before it is sent.
- **D-5** A detector MAY raise a restriction. It MUST NOT lower one set by a label.
- **D-6** Detector misses and false alarms MUST be measured on test data that resembles the organization's own.

[SCOPE](https://github.com/amitgandhi18/scope) is one label format that meets D-1. Any equivalent format qualifies if it carries source, classification, authorized use and issuer. Where a label has an expiry, the gateway SHOULD check it and apply the stated expiry behavior.

### 5.4 Level 4: Accountable

*Every decision can be explained later from its record.*

- **A-1** Every decision on a governed route MUST produce a decision record, including refusals.
- **A-2** An approval MUST be tied to specific content, one purpose, one recipient and an end date.
- **A-3** Requesters MUST NOT approve their own requests.
- **A-4** Records MUST be protected against undetected change and MUST NOT contain the content itself.
- **A-5** A reviewer who was not involved MUST be able to explain a decision from its record and the policy version it names.

## 6. Testing a level

A level is claimed only when every test up to that level passes. The tests, and the requirements each one checks, are in [TESTS.md](./TESTS.md).

## 7. Stating a claim

A claim names the level, the route, the test date, the number of exemptions and, from Level 3, the detector results. For example:

> Level 3 for coding agents to Provider X, tested on [date]. Exemptions: [number]. Detector miss rate: [rate] on [test set].

A claim for one route says nothing about any other route.

## 8. Limits

- **Passing does not mean nothing leaks.** Detectors miss things. The publisher of one open-weight detector [warns](https://openai.com/index/introducing-openai-privacy-filter/) that it can miss uncommon identifiers and is not a compliance certification.
- **Labels can be wrong or lost.** An agent that rewrites data may drop its label, which is why test T3.2 exists.
- **This is not legal advice or certification.** Conformance does not establish compliance with any law or contract.
- **The framework is untested.** This draft has not yet been tried by an adopting organization.

## 9. Open questions

- Should Level 3 set a maximum detector miss rate, or only require that the rate is published?
- How should labels combine when an agent mixes many sources in one long session? "Strictest" also needs an agreed order, and not every classification scheme has one.
- Should agent tool calls to third parties be covered in the next version?
- Which controls in the CSA AI Controls Matrix does each level support? A mapping is planned.

## 10. Versioning

This is v0.1, a draft for feedback. Breaking changes are expected before v1.0.
