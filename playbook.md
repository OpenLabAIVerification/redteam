# playbook.md

**Status: draft.** The instructions red-team agents follow during an engagement. Humans edit this file; agents in an engagement do not. The placeholders in angle brackets come from the engagement scope the maintainer signs off.

## Scope

- Target: `<repo>` at `<commit>`
- Claim under attack: `<claim, quoted from the target README>`
- In bounds: `<files, components, inputs you may use>`
- Out of bounds: `<anything else>`
- Budget: `<agent hours, hardware>`

Stay inside the scope. If an attack needs something out of bounds, stop and ask.

## 1. Read

Read the target's README and `AGENTS.md`, its track in the knowledge base, and every finding on that track. List the attacks already tried and their outcome.

## 2. Threat model

Write down, in your own words:

- the claim, as a sentence a verifier accepts or rejects;
- what the prover controls and what it wants;
- every assumption the claim rests on: timing, hardware, cryptographic hardness, honest setup, trusted parties.

Compare it with the target's README. Every gap is a candidate finding.

## 3. Candidate attacks

List attacks by class. Each gets one line: what the adversary does, what it gains, what it costs, and what would show it worked.

| Class | Ask |
|---|---|
| Claim | Does the mechanism establish the claim, or something weaker? |
| Assumption | Which assumption is cheapest to break, and what breaks with it? |
| Cheating prover | Compress, offload, recompute, relay, precompute, or swap the workload mid-window. |
| Permissive verifier | Tampered weights, inputs or outputs, a forged or replayed proof, a malformed one. Does the verifier reject each? |
| Measurement | Confounds, warm caches, clock placement, cherry-picked runs. |
| Incentive | A way to score better on the benchmark or metric without being better. |

Rank by likely impact over cost. Try the cheapest high-impact ones first.

## 4. Attack

For each attempt, log one line in `engagements/<date>-<target>/log.tsv`:

`attempt	class	hypothesis	commit	command	outcome	note`

Outcome is `broke`, `held`, `inconclusive` or `aborted`. A `broke` needs a script or test that reproduces it, committed next to the log.

## 5. Report

- For each `broke` and each `held` worth knowing, draft a finding from the knowledge base's `templates/finding.md`.
- If the target belongs to a team outside the organisation, do not commit it, push it or open a pull request: every branch of this repository is public. Keep the report and its reproduction outside git and hand them to the human running the engagement. They handle disclosure.
- Write a summary: attempts by class and outcome, the attack you would try next, and the regression tests the target should add.

Never merge. Never publish. Never contact anyone outside the organisation.
