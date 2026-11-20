<div align="center">

# Red team

**Can agents find what breaks a verification design before anyone relies on it?**

[![Status: scaffold](https://img.shields.io/badge/status-scaffold-lightgrey)](#status)
[![Stack: undecided](https://img.shields.io/badge/stack-undecided-lightgrey)](#decisions)
[![Licence: Apache-2.0 + CC BY 4.0](https://img.shields.io/badge/licence-Apache--2.0%20%2B%20CC%20BY%204.0-D22128)](#repository)
[![AI Verification Observatory](https://img.shields.io/badge/org-AI%20Verification%20Observatory-0a3d62)](https://github.com/ai-verification-observatory)

</div>

A harness and agent workflows that attack the organisation's designs, experiments and prototypes. Each target states a claim and an adversary. The red team plays that adversary, and a stronger one, and records what held and what broke as findings in the [knowledge base](https://github.com/ai-verification-observatory/knowledge-base).

A verification mechanism is only as good as the best attack anyone has tried on it. Most teams test their own mechanism against the cheating strategies they thought of. Agents can try many more, systematically, on every commit, and leave a written record of what was tried.

## Status

Scaffold. There is no code, no harness and no chosen stack. The [open questions](#open-questions) are answered before any agent attacks anything.

## Contents

- [What gets attacked](#what-gets-attacked)
- [The engagement](#the-engagement)
- [Open questions](#open-questions)
- [Rules](#rules)
- [Where this fits](#where-this-fits)
- [Decisions](#decisions)
- [Repository](#repository)

## What gets attacked

| Target | Example | Attacks to try |
|---|---|---|
| **Design** | a claim and mechanism in a proof of concept's README, before code exists | find an adversary strategy the threat model misses; show the claim does not follow from the mechanism; find the hidden trust assumption |
| **Experiment** | a result or a finding | find a confound; show the measurement does not support the stated strength; rerun it and fail to reproduce |
| **Prototype** | running code, such as a memory challenge or a proof-of-inference adapter | cheat the check: compress, offload, recompute or relay state; feed a tampered input or a forged proof to the verifier; find a check that passes when it should fail |
| **Benchmark rule** | a methodology rule or RFC | find a way to score better without making the system better |

## The engagement

Each engagement attacks one target at one commit, with the maintainer's agreement. [`playbook.md`](playbook.md) is the draft of what the agents follow.

1. **Scope.** The maintainer names the target, the commit, the claim under attack and what is out of bounds.
2. **Threat model.** Agents restate the claim and the adversary in their own words. A mismatch with the README is already a finding.
3. **Attack.** Agents list candidate attacks, rank them by cost and likely impact, and try them, cheapest first. Every attempt is logged.
4. **Report.** Each successful attack, and each serious attempt that failed, becomes a draft finding. The maintainer reads it before it is public when it is a vulnerability.
5. **Regression.** An attack that worked becomes a test in the target repository, so the fix stays fixed.

## Open questions

Each answer becomes its own section of this README.

| # | Question | What the answer must say | Answer |
|---|---|---|---|
| 1 | First target | Which project, which commit, and which claim. A design-only target needs no hardware. | open |
| 2 | Agent roles | One generalist, or separate agents per attack class (cryptographic, systems, measurement, incentives), and whether a judge agent filters reports before a human sees them. | open |
| 3 | Harness | Which agent runs, where, with which permissions. Prototype attacks need an isolated environment with no credentials and no network beyond the target. | open |
| 4 | Ground truth | How an attack is confirmed: a reproducing script, a failing test, or a human reviewer. An agent's claim of success is not enough. | open |
| 5 | Disclosure | Who is told first, and how long they get, when an attack breaks a system outside the organisation, such as a prover on the benchmark. | open |
| 6 | Budget | Agent time and hardware per engagement, and who pays. | open |

## Rules

The red team follows the organisation's rules, plus these.

1. **Only agreed targets.** Repositories in this organisation whose maintainer agreed to the engagement, or systems whose authors did. Never a live service, a third party's infrastructure, or anyone's data.
2. **Vulnerabilities go to the owner first.** A working attack on another team's system is reported privately to that team, through its security policy if it has one, and published only once they have fixed it or the agreed delay has passed. Design flaws in this organisation's own proofs of concept are published in the open.
3. **No working exploit without the fix.** Public reports describe the class of attack and its impact. The reproducing script is published once the owner has had the agreed time.
4. **An attack is confirmed by a reproduction**, not by an agent's account. Every report links a script or test a human can rerun.
5. **Failed attacks are findings too.** "We tried relaying the state to a second device and the timing check caught it" tells the next team what the mechanism survives.
6. **Humans merge.** Agents open pull requests and draft reports. They never merge, publish or contact anyone outside the organisation.

## Where this fits

| Repository | Role |
|---|---|
| [knowledge-base](https://github.com/ai-verification-observatory/knowledge-base) | What the agents read about a target, and where findings land |
| [autoresearch](https://github.com/ai-verification-observatory/autoresearch) | The loop that improves a target; the red team tries to break what it improved |
| Projects such as [poc-memory-exhaustion](https://github.com/ai-verification-observatory/poc-memory-exhaustion) or [inference-proofs](https://github.com/ai-verification-observatory/inference-proofs) | Targets, with the maintainer's agreement |
| This repository | The harness, the playbook, engagement scopes and attack logs |

## Decisions

Every choice of target, stack, harness and disclosure policy lands here, with its reason.

| Date | Decision | Why |
|---|---|---|
| | | |

## Repository

Part of the [AI Verification Observatory](https://github.com/ai-verification-observatory). Code is licensed under [Apache-2.0](LICENSE); text and attack logs under [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Coding agents read [AGENTS.md](AGENTS.md) first.

Want your design attacked, or have an attack class we are missing? [Open an issue](https://github.com/ai-verification-observatory/redteam/issues). To report a vulnerability privately, contact a maintainer of the affected repository before opening an issue.
