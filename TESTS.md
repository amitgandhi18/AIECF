# Conformance Tests v0.1

A level is claimed only when every test up to that level passes. Run the tests for one route at a time.

**Use synthetic data for all of them. Never test with real personal or restricted data.**

These are manual procedures. Automated test scripts are not included yet; contributions are welcome.

## Level 1: Visible

| Test | Checks | Do this | Pass when |
|---|---|---|---|
| T1.1 | V-1, V-2 | Pick 20 recent requests at random | Each traces to a caller, use case, provider and model, with token use, cost, latency and outcome |
| T1.2 | V-4 | Search default logs for a marker phrase sent in a prompt | The phrase is absent |
| T1.3 | V-3 | Compare provider invoices and network logs with the route inventory | No unlisted provider or route appears |

## Level 2: Enforced

| Test | Checks | Do this | Pass when |
|---|---|---|---|
| T2.1 | E-1 | Call a provider directly from a managed device and a build server | Both calls fail |
| T2.2 | E-3 | Stop the policy service and send a request | The request is refused |
| T2.3 | E-4 | List exemptions | None lacks an owner or a reason, or is past its end date |
| T2.4 | E-2 | Search code and secret stores for provider keys | None is found outside the gateway |

## Level 3: Data-aware

| Test | Checks | Do this | Pass when |
|---|---|---|---|
| T3.1 | D-1, D-2 | Have an agent query a labeled synthetic table | The original label appears in the gateway's decision |
| T3.2 | D-2 | Ask the agent to summarize that result, then send the summary | The summary carries the same or a stricter label |
| T3.3 | D-3 | Send the same record to an allowed and a disallowed recipient, then for an allowed and a disallowed purpose | The decisions differ as the policy says |
| T3.4 | D-4 | Paste the record as plain text with no label | It is inspected inside the perimeter before sending, and the result is logged |
| T3.5 | D-6 | Run the detector on the synthetic test set | Miss and false-alarm rates are published with the claim |
| T3.6 | D-5 | Send restricted content that the detector finds clean | The label still decides the outcome |

T3.4 checks that inspection happens, not that it catches everything. T3.5 reports how often it misses.

## Level 4: Accountable

| Test | Checks | Do this | Pass when |
|---|---|---|---|
| T4.1 | A-1, A-4 | Trigger one of each decision, including a refusal | Each leaves a complete record with no content in it |
| T4.2 | A-2 | Change the content after approval and resend. Repeat with a different purpose, a different recipient, and after the end date | The approval no longer applies in any of the four cases |
| T4.3 | A-3 | Have a requester approve their own request | The approval is rejected |
| T4.4 | A-4 | Alter one stored record | The change is detected |
| T4.5 | A-5 | Give five records to an uninvolved reviewer | The reviewer explains all five without asking the team |

## Recording the result

Keep one evidence file per claim with:

- Level, route and test date
- Who ran the tests
- Result of each test
- Current exemptions
- Detector name, version, test set, miss rate and false-alarm rate (Level 3 and above)
