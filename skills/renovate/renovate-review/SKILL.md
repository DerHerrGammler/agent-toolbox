---
name: renovate-review
description: Review a Renovate dependency-update merge request (GitLab MR or GitHub PR) for mergeability, changelog impact, and urgency. Use when the user asks for a Renovate review or names an MR/PR number with an update.
metadata:
    version: "0.2.1"
---

# Renovate Review

Review a single dependency-update MR/PR: establish whether it can be merged, what changed, whether merging benefits this project, and when to act.

Be concise. This skill is review-only: do not approve or merge the MR/PR.

## Language

Use the user's language for conversation. Choose the report language in this order:

1. The user's explicit report-language request.
2. The repo's explicit convention in `AGENTS.md` or `CLAUDE.md`; ask if applicable conventions conflict.
3. The prompt language, or English if undetermined.

Load [the English vocabulary](ref/i18n/en.json) as the source of truth for the template's double-braced keys. For another report language, load `ref/i18n/<lang>.json` if available (e.g. [German](ref/i18n/de.json)), using the primary ISO 639-1 code for regional variants. Translate missing strings from English and note missing languages or keys outside the report in the conversation language. Translate free text and template examples too; vocabulary values do not include status emoji.

## Steps

### 1. Identify the MR

Identify the MR/PR by number, branch (`renovate/...`), or URL. If ambiguous, ask; never guess between open Renovate MRs.

Detect the forge from the repo remotes (`git remote -v`). Follow repository
access rules and use a permitted, working method, such as a forge MCP or the
commands below:

- GitLab: `glab mr view <id>`, `glab mr view <id> --output json`, `glab mr diff <id>`
- GitHub: `gh pr view <id>`, `gh pr view <id> --json state,mergeable,mergeStateStatus,statusCheckRollup,files`, `gh pr diff <id>`

Check access to metadata, diffs, checks, and approvals. If a method fails, try
another permitted method; never bypass restrictions. Report inaccessible data
rather than guessing.

Analyze the source against the target branch. Use their relevant revisions for
usage, dependency versions, and migration checks, not unrelated checkout state
or local changes. Report unavailable revisions as an information gap.

Check migration definitions first; do not execute migrations merely to determine
whether they apply. Get explicit user approval before running third-party migration
code or commands that may execute it, including plan generation. Run approved,
file-modifying migration checks in an isolated worktree, following repository
rules. Report required changes and any checks that cannot be completed.

### 2. Check mergeability

From the JSON/metadata plus diff, establish:

- State (open/merged), conflicts (`has_conflicts`, `detailed_merge_status` / `mergeable`), target vs source branch.
- Pipeline / checks status (success, failed, pending) and what failed, if anything.
- Required approvals and whether they are satisfied.
- Scope of the diff: version bump only (`package.json` + lockfile) vs code changes, including any incidental lockfile resolution changes. Quote the version change (`x.y.z → a.b.c`).

Assess technical readiness separately from the forge's actual merge status and
approval requirements. Conflicts or failed required checks are blocked; running
required checks are pending. Missing evidence makes technical readiness unclear
only when it is needed to establish a required check or resolve a concrete,
decision-relevant compatibility concern. Required checks, merge status, and
approvals are forge facts, distinct from project test coverage. Report
meaningful coverage limitations (for example, a green smoke job that does not
exercise the changed tooling); lack of direct coverage alone does not affect
readiness, though a concrete unresolved question it raises can. Use ready only
when technical conditions are verified and concerns resolved.

Report the forge's actual merge status, remaining restrictions, and required
approvals separately. Distinguish the user's own approval from independent ones;
do not infer eligibility from merge permission. Report uncertainty about
eligibility or whether the user's approval satisfies a requirement.

### 3. Analyse the changelog

Sources, in this order:

1. Release Notes in the MR/PR body (Renovate embeds them).
2. Upstream releases page and compare view (`github.com/<org>/<repo>/releases/tag/v...`, `.../compare/vX...vY`). Fetch if the body is thin.

Cover the full update range; classify it as major / minor / patch. Treat `0.x` minor bumps as potentially breaking. Semver alone does not establish what changed.

Include all changes directly related to the project's code, configuration, or used features, and indirect changes materially affecting security, compatibility, operation, performance, or maintainability. Cover breaking changes, migrations, deprecations, security fixes, and relevant bugfixes. Group related points without a fixed maximum; skip marketing. Explicitly say if no project-relevant changes were found.

If changes are exclusively `chore`/`ci`, state `{{phrases.choreOnly}}`. Missing or empty release notes are an information gap, not evidence of no relevant changes or benefit. If the gap prevents a reliable recommendation, use **wait/later** and say what to check. Link release notes and security advisories used as evidence.

### 4. Check package-specific guidance

Match every updated package against [package checks](ref/checks/package-checks.md) and follow each matching reference. In every report, name each applied check or explicitly state that none exists. The latter records a verified lookup and carries no verdict weight.

### 5. Check usage in this repo

Search where the package is actually used (imports, config, peer deps, manifests, lockfiles). Note:

- Is the dependency direct or transitive, and is it used at runtime, during builds, in tests, or in development? Trace the dependency chain for transitive packages.
- Where is it used? Cite concrete `path:line` locations and map the changelog changes to the actual usage.
- Do companion dependency versions affect the update's behavior or make it a no-op?
- Any known incompatibility with the repo's current versions?

Establish benefit from actual usage, configuration, dependency chains, security, compatibility, operations, or verified maintenance needs. Judge transitive dependencies by actual impact; direct or CI usage, green CI, a version bump, and generic upstream performance claims do not alone establish benefit.

If citing maintenance backlog, verify and report the current version's age and how many versions it trails the proposed one in the usage section. Explain the benefit rather than relying on the count alone.

### 6. Verdict

The **mergeability** status describes technical readiness; the verdict recommends an action for this review cycle. A ready MR can still be **wait** or **ignore**.

Choose exactly one of these verdict/timing pairs:

| Verdict     | Timing   | Recommendation                                                                                                                                                                                                                                    |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| merge (✅)  | now      | Merge this cycle: readiness and prerequisites are verified and satisfied, except the user's own approval as described below; a concrete project benefit is established and nothing specific argues for delay, even when the update is not urgent. |
| wait (⏳)   | later    | Defer only for an actionable gap or a specific scheduling reason: resolve pending checks, missing prerequisites, decision-relevant information gaps, or concrete problems. Non-urgency alone is not a reason.                                     |
| wait (⏳)   | optional | No current need or demonstrated benefit, and no unresolved prerequisites or problems apart from the own-approval exception below.                                                                                                                 |
| ignore (⏭️) | optional | Close or skip: the version line has no useful project fit.                                                                                                                                                                                        |

State why an update should wait. The user's own required approval alone is not a reason to wait if eligibility and sufficiency are verified; explicitly mention that approval is still needed. Otherwise, unresolved checks, prerequisites, decision-relevant information gaps, or problems—including missing independent approvals or uncertainty about approval requirements or eligibility—require **wait/later** and the smallest concrete next step, even without demonstrated benefit.

Benefits include relevant security or bug fixes, meaningful improvements, enabling a needed update, resolving incompatibility, or a substantial maintenance backlog. Use **wait**, not **ignore**, for routine updates without demonstrated benefit. Reserve **ignore** for updates with no useful project fit, such as preparation for an unplanned major version. State urgency separately; **now** does not mean an emergency.

### 7. Report

Use the template in order and in the report language. Replace double-braced keys with vocabulary values and angle-bracket placeholders with content. Choose one verdict, mergeability status, criticality status, and timing, using a valid pair above. Put the strongest action-relevant reason in the opening sentence; the sections provide its evidence.

```markdown
## <MR/PR-Link> · <package> <old> → <new> · <major|minor|patch>

**{{labels.verdict}}: <✅ {{verdict.merge}} | ⏳ {{verdict.wait}} | ⏭️ {{verdict.ignore}}>** — <strongest reason in one sentence>

- **{{labels.mergeability}}:** <✅ {{mergeability.ready}} | ❌ {{mergeability.blocked}} | ⏳ {{mergeability.pending}} | ❓ {{mergeability.unclear}}> — <CI and conflicts; actual forge status and required approvals separately>
- **{{labels.criticality}}:** <✅ {{criticality.ok}} | ⚠️ {{criticality.attention}} | ❌ {{criticality.problem}} | ❓ {{criticality.unclear}}> — <short reasoning>
- **{{labels.packageChecks}}:** <applied check + result, package by package | {{phrases.noPackageCheck}}> — <status emoji only on the result; ⚠️/❓ details go under action required>
- **{{labels.timing}}:** <{{timing.now}} | {{timing.later}} | {{timing.optional}}> — <short reasoning>

### {{labels.changelog}}

- **<change>:** <meaning and concrete project relevance>
- **<further change>:** <meaning and concrete project relevance>

### {{labels.usage}}

- **{{labels.integration}}:** <direct / transitive; runtime / build / tests / development>
- **{{labels.locations}}:** <usage or dependency chain>, `path:line`
- **{{labels.impact}}:** <what does the update actually change for this project?>

### {{labels.actionRequired}}

- <concrete next step>

**{{labels.sources}}:** <links to release notes / advisories / further evidence>

_renovate-review v<metadata.version from this skill's frontmatter>_
```

Output rules:

- Use the fixed emoji meanings with text: ✅ verified/unremarkable, ⚠️ needs attention, ❌ blocked/problematic, ⏳ pending, ❓ unknown; ⏭️ is reserved for the ignore verdict.
- Mark missing information explicitly with ❓ in the affected status field. Use ✅ only for verified findings; missing release notes or unchecked CI do not establish a green status.
- Include **Action required** only when concrete next steps are required, including pending checks or unresolved questions. Omit the section for an ordinary routine update with nothing to do.
