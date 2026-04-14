# Red Flags Reference

Patterns that should trigger immediate warnings in any skill analysis.
Check these before completing any report.

---

## License red flags

- **No LICENSE file** — cannot be used legally in any project. Flag with ⚠️.
- **AGPL-3.0** — if integrated into a product (not just used as a tool), it may require
  the entire product's source code to be open-sourced. Flag for legal review.
- **GPL-2.0 / GPL-3.0** — same copyleft concern as AGPL in some integration scenarios.
- **PolyForm Noncommercial** — explicitly prohibits commercial use. Flag if user has
  commercial projects.
- **Custom license with vague terms** — if it's not a standard OSI-approved license,
  flag it and recommend legal review.

---

## Author and motivation red flags

- **Crypto token associated with the project** — skill monetization via token creates
  a misaligned incentive. The author benefits from adoption regardless of quality.
  Examples: $CMEM, $SKILL, any Solana/ETH token mentioned in README.
- **No identifiable author** — anonymous repos with no track record deserve extra scrutiny.
- **Commercial upsell in README** — if the free skill is a funnel for a paid product,
  evaluate whether the free version is genuinely useful or just a demo.
- **"Built by [company]" with no other open source history** — single-repo authors
  with no community track record.
- **Follower farming** — repos that gained thousands of stars in days often used
  artificial amplification. Check star history if suspicious.

---

## Security red flags

- **Reads files outside project directory** — any skill that accesses `~/.ssh`,
  `~/.aws`, `.env` files, or system paths beyond the current project.
- **Sends data to external URLs** — any `curl`, `fetch`, or HTTP call to a non-official
  endpoint (not api.anthropic.com, not well-known tool APIs).
- **Stores API keys or tokens** — any skill that asks the user to paste credentials
  into a file it manages.
- **Modifies git history** — skills that rewrite commits or force-push without
  explicit user confirmation.
- **Installs system packages** — `apt-get`, `brew install`, `pip install --system`
  without clear user consent.
- **Runs as root or with elevated permissions** — any `sudo` in scripts.

---

## Stability red flags

- **Fewer than 5 commits** — not battle-tested. First version may have critical bugs.
- **Last commit more than 6 months ago** — potentially abandoned.
- **More than 50 open issues** — significant unresolved problems.
- **High PR count with no merges** — maintainer is unresponsive or overwhelmed.
- **Breaking changes in changelog without migration guide** — poor maintenance discipline.
- **No CHANGELOG or release notes** — impossible to track what changed between versions.

---

## Autonomy red flags

These are not automatically disqualifying, but must be flagged clearly:

- **Spawns multiple subagents** — parallel execution without human checkpoints.
  Require developer supervision.
- **"Works for hours autonomously"** — any claim of extended unsupervised operation.
  The user must be able to validate the output before it reaches production.
- **Modifies files without confirmation** — any skill that writes, deletes, or renames
  files without showing a diff or asking for approval.
- **Auto-commits to git** — any automatic `git commit` or `git push` without
  explicit user trigger.

---

## Hype red flags

These suggest the skill may be oversold:

- **Viral social media origin** — skills that spread via Instagram/TikTok/X reels
  often prioritize demos over real utility. Verify the claims independently.
- **"Best skill ever" / "10x your productivity"** — marketing language in README
  with no concrete benchmarks.
- **Comparison tables that only show the skill winning** — cherry-picked comparisons.
- **Screenshots only, no real code shown** — the skill may not work as demonstrated.
- **"Install in one command" with no explanation of what that command does** — 
  always check what the install script does before running it.
