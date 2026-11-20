# AGENTS.md

Instructions for coding agents and humans working in this repository. `CLAUDE.md` imports this file, so every agent reads the same rules.

## Project

A harness and agent workflows that attack the organisation's designs, experiments and prototypes. `README.md` holds the targets, the engagement steps, the open questions and the rules. `playbook.md` is what agents follow during an engagement. Where an open question is still blank, ask a maintainer before building on an assumption.

## No stack yet

Agent harness, language, isolation and first target are not chosen. Do not pick them yourself. Once decided, record the decision and its reason in `README.md` § Decisions, then fill in § Commands below.

## Rules

1. **Only attack a target with a signed-off scope.** No scope file, no engagement. Never touch a live service, third-party infrastructure or anyone's data.
2. **Humans edit `playbook.md`.** An agent in an engagement never edits it.
3. **Vulnerabilities in systems outside the organisation stay private** until the human running the engagement says otherwise. Nothing that describes them is committed or pushed to this repository, on any branch: it is public.
4. **Confirm by reproduction.** A successful attack ships with a script or test that reproduces it. Without one, its outcome is `inconclusive`.
5. **Log every attempt**, including the ones that held and the ones you aborted. Never delete an attempt from a log.
6. **Never merge, publish or contact anyone** outside the organisation.
7. **No secrets, hosts or personal data** in code, logs, results or commit messages.
8. **Precise language.** Say what broke, under which assumption, at what cost to the adversary. No "insecure" or "broken" without that.

## Knowledge base

Shared findings live in https://github.com/ai-verification-observatory/knowledge-base.

- Before an engagement, read `index.md`, the target's track and every finding that names it. Do not repeat an attack a finding already records without saying what is different.
- After an engagement, draft findings from `templates/finding.md` for attacks that broke the target and for serious attempts that held, following the knowledge base's `AGENTS.md`. Rule 3 above comes first.

## Commands

None yet.

## Layout

| Path | What |
|---|---|
| `README.md` | targets, engagement steps, open questions, rules, decisions |
| `playbook.md` | instructions for agents during an engagement, edited by humans |
| `AGENTS.md` | this file |
| `CLAUDE.md` | imports this file |

Add a row for each top-level folder you create, such as `engagements/` once the first one runs.

## Writing style

Plain, dense, active voice, short sentences. Numbers carry units and conditions.
