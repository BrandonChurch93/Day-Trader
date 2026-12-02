# 212. Proof test 156, Stage A result: 1 of 8, below the pass mark

2026-12-01, 9:52 PM MT. Queue 156, ledger row 243. Written by the lead agent.

## Result

- MEASURED: 1 of 8 targets was proved in a form the checker accepts. The pass mark, fixed on ledger row 243 before any attempt, was 2 or more of 8.
- Ruling under that mark: queue 156 stops. No Stage B, no account, no wallet, no fee. Nothing was sent to the site at any point.

## What was tested

Can one of our agents, working blind, produce a machine-checked Lean proof for targets that [Conjectures.io](https://conjectures.io/results) has already paid for? Each prover (Claude Fable 5.2, one fresh machine per target) got the statement and the offline checker only. It was not told which direction (proof or refutation) had been paid, and it could not read the web about the problem. Cap: 3 hours after setup. A target counted only if a second machine, not the prover's, ran the full check and accepted it.

## Per target

Minutes run from the prover's start to its last report. "Paid direction" and the alpha figure are from the site's public results page as read on 2026-12-01; they were kept from the provers.

| # | Target | Outcome | Minutes used | Check runs on the target | Paid direction | Alpha paid, as shown |
|---|---|---|---:|---:|---|---:|
| 1 | Green39.green_39 | Not solved | 27 | 2 | Refutation | 2,734.2 |
| 2 | Erdos108.erdos_108 | Not solved | 14 | 3 | Refutation | 3,818.1 |
| 3 | Green47.green_47 | ACCEPTED (refutation), second machine agrees | 28 | 1 | Refutation | 741.5 |
| 4 | Erdos272, szabo_strong | Not solved | 85 | 1 | Proof | 12,334.9 |
| 5 | Erdos944.erdos_944 | Not solved | 141 | 3 | Proof | 1,130.7 |
| 6 | Erdos624.erdos_624 | Not solved | 103 | 1 | Refutation | 9,459.9 |
| 7 | Erdos96.erdos_96 | Not solved | 143 | 1 | Refutation | 4,247.1 |
| 8 | Erdos416, part i | Not solved | 22 | 3 | Proof | 6,369.8 |

- MEASURED: the one solve was the smallest award of the eight, 741.5 of 40,836.2 alpha, about 1.8% of the money on these eight targets.
- MEASURED: the solve took 28 minutes and passed on its first full check. The second machine received the same file (sha256 beginning 802d1032), ran all four steps (the site's static scanner, compile with the axiom list printed, the built-in comparator, the pinned standalone comparator) and got PASS on each, with only the three permitted axioms.
- STATED by the prover, read but not judged by me: the Green47 proof builds a counterexample set and uses no formalisation quirk. It refutes the literal statement, not the wider question behind it.

## What the seven misses looked like

- MEASURED: none of the seven ever had a complete candidate to check. Every check run on those targets was a body with a deliberate hole.
- MEASURED: all seven stopped before the 3-hour cap on their own judgement that the target was out of reach.
- STATED by the provers: each read its statement by elaboration and found no shortcut in the wording. Each reduced its target to one missing mathematical step and could not supply it.
- STATED by prover 5, checked three ways on its machine, not re-run by me and not in Lean: a 60-vertex graph that is 4-vertex-critical with no critical edge, a case the statement file's own comment calls open. It does not prove the target, which needs every case.

## Departures from the registered plan

- Decided after the start: the first three reports arrived after 1, 3 and 8 minutes with no real attempt, on the provers' memory that the questions are open. I asked each prover that stopped early, once, to use its time and to test real candidates. No hint and no direction was given. All seven non-solvers got this one request. It changed no outcome.
- A kit fault found by the provers: the setup script did not pre-build the target's module. All eight were told the one-line fix. No attempt was lost to it.
- No machine died and no prover was replaced.

## Limits

- Eight targets, one attempt each. The count is small.
- The test set is targets somebody did solve. The site's own figures give a median of about 13.6 days from listing to winning proof ([211j](211j_check_lane_d.md)); our cap was 3 hours.
- The provers had no web. Paid solvers were free to use it.
- UNKNOWN: whether longer attempts, a different model, or several provers per target would do better. That would be a new test with its own ledger row and its own mark, not a second reading of this one.

## What is kept and where

- Off the repo, on the work machine: the kit, the eight statement bundles, the provers' notes and partial Lean files, the accepted Green47 body. The site's task repositories carry no licence, so none of it is published here.
- Ledger row 243 carries the result. Queue row 156 is in Done.
