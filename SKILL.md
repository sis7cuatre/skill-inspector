---
name: skill-inspector
description: >
  Analyze any GitHub skill/plugin before installing it. Use this skill whenever
  the user shares a GitHub URL of a Claude Code skill, agent plugin, or AI coding
  tool and wants to know if it's worth installing. Triggers on: "analyze this skill",
  "should I install this", "is this skill safe", "review this GitHub plugin",
  or any GitHub URL shared in context of Claude Code skills, agent skills, or
  AI coding plugins. Also triggers when user asks about skills from social media
  recommendations (Instagram, Twitter/X, LinkedIn, YouTube, Reddit). Produces
  a structured audit report with verdict, compatibility, risks, and a score.
  Works in both Claude Code and Claude.ai Chat.
---

# Skill Inspector

Audit any Claude Code skill or AI agent plugin before installing it.
Produces a clear verdict — install, install with reservations, or do not install —
with structured analysis of security, compatibility, and real value.

## Context file

Before the first analysis of a session, check if the user has provided a
`skill-inspector-context.txt` file. If present, read it silently and use it
to personalize every analysis in the session. If absent, proceed with a
generic analysis and note at the end that the user can add a context file
to personalize future reports. See `references/context-template.txt` for
the template.

## Trigger

When the user provides a GitHub URL or mentions a skill name, activate immediately.
Do not ask for confirmation. Go straight to the analysis workflow.

## Analysis workflow

### Step 1 — Fetch the repository

Read in this order, stopping when you have enough information:
1. `README.md` — what it does, installation, requirements
2. `SKILL.md` or `.claude/skills/*/SKILL.md` — exact instructions the skill gives Claude
3. Open issues tab — look for critical bugs, security concerns, unresolved problems
4. `LICENSE` file — identify the license type
5. Repository metadata — stars, forks, commits, last update, contributors

If you cannot access the repository (private, deleted, or blocked), say so
clearly and do not invent data.

### Step 2 — Read the context file (if provided)

Apply the user's profile and projects to calibrate:
- Compatibility scores per project
- Risk level based on their technical capacity
- Relevance of the skill's features to their actual workflow

### Step 3 — Generate the audit report

Output the report using the exact format defined in `references/report-format.md`.

---

## Core evaluation criteria

Always evaluate these dimensions regardless of what the skill does:

**Security**
- Does it execute scripts or external code?
- Does it run autonomous agents without human checkpoints?
- Does it access sensitive files, credentials, or environment variables?
- Does it make external network calls?
- Does it have a clear, permissive license (MIT, Apache)? Flag AGPL, GPL, or no license.
- Are there red flags in the repo (crypto tokens, commercial upsells, opaque authors)?

**Stability**
- How many open issues? (<10 ok, 10–50 warn, >50 danger)
- How many open PRs without merge? (high count = maintenance debt)
- When was the last commit? (>3 months = potentially abandoned)
- How many total commits? (<5 = not battle-tested)
- Star count and fork count as community validation signals

**Compatibility**
- Does it work in Claude.ai Chat, Claude Code, or both?
- Does it require external tools (Python, Node, Semgrep, Docker, etc.)?
- Does it require specific OS or environment?
- Does it conflict with other common skills?

**Real value**
- What does it actually do vs. what marketing claims?
- Is the same capability already available natively in Claude or via existing skills?
- Is it solving a real problem or adding complexity for its own sake?

**Autonomy risk**
- Does it spawn subagents that work for extended periods without supervision?
- If yes: flag clearly and state that technical oversight is required

---

## Scoring rules

Scores are always integers from 0 to 10.

**Compatibility /10** — How well does it fit the user's actual workflow and environment?
- 9–10: Works perfectly in their main environment, no setup needed
- 7–8: Works well with minor setup or one condition
- 5–6: Works but requires Claude Code or technical configuration
- 3–4: Limited fit, requires significant technical capacity
- 0–2: Does not fit their workflow at all

**Risk /10** — How dangerous is it to install? (10 = maximum risk)
- 0–2: No scripts, no autonomy, MIT license, clean repo
- 3–4: Some scripts but well-contained, low issue count
- 5–6: External dependencies, moderate issues, or autonomy without checkpoints
- 7–8: High autonomy, many issues, AGPL license, or red flags
- 9–10: Security concerns, no license, crypto tokens, or opaque author

**Value /10** — How much real utility does it add?
- 9–10: Solves a real problem, no native alternative, immediate impact
- 7–8: Useful with some conditions or setup
- 5–6: Nice to have but not essential
- 3–4: Duplicates native Claude functionality or existing skills
- 0–2: No clear value for this user

---

## Verdict rules

**INSTALL** — All three conditions met:
- Compatibility ≥ 7
- Risk ≤ 4
- Value ≥ 7

**INSTALL WITH RESERVATIONS** — Mixed signals:
- Compatibility ≥ 5 AND Risk ≤ 6 AND Value ≥ 5
- Or: high value but requires developer to install/manage
- Always state the specific reservation clearly

**DO NOT INSTALL** — Any of these:
- Risk ≥ 7
- No clear license
- Compatibility < 4
- Value < 4
- A clearly better alternative exists

---

## Reference files

- `references/report-format.md` — Exact output format for the audit report
- `references/context-template.txt` — Template for the user's personal context file
- `references/red-flags.md` — Extended list of warning patterns to check
