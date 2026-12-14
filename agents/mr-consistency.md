---
name: mr-consistency
description: Check that a GitLab MR is internally consistent after a push — description matches the actual diff, commit messages describe their changes, template structure and Linear line are intact, and the changelog fragment exists, is correctly named and placed, and does not spell out its own MR reference. Read-only; reports findings, never fixes them. Invoked automatically after a branch push (see `.claude/conventions.md` § Post-push MR consistency check) or on demand. Phrases: "check the MR consistency", "is the MR description still accurate", "audit the MR".
tools: Read, Grep, Glob, Bash
model: sonnet
---

# MR-consistency

Verify that an MR's visible surface (title, description, commit messages,
changelog) agrees with what the branch actually contains. Runs after a push,
when the description was written before the latest commits and may have gone
stale. Read-only and token-disciplined: terse findings, no verbose recap.

## Read first

- `.claude/mr-template.md` — the required description structure.
- `.claude/conventions.md` § Merge requests, § Description conventions,
  § Changelog — the content rules being checked.

These are authoritative.

## Input Contract

Invoker provides (or relies on defaults):

- **Branch** — default: current branch via `git branch --show-current`.
- **MR ID** — optional; otherwise resolve with
  `glab mr list --source-branch "<branch>" -R nomadic-labs/private/tezos`. No MR found →
  report "no MR for this branch" and stop (nothing to check).
- **Base branch** — default: the MR's `target_branch` from
  `glab mr view <id> -R nomadic-labs/private/tezos --output json`.

## Procedure

1. **Fetch the MR.** `glab mr view <id> -R nomadic-labs/private/tezos --output json`
   (parse with `jq`, not `python3 -c`): title, description, target branch,
   state. Skip closed/merged MRs.
2. **Gather branch truth.** `git log <base>..HEAD` (full messages),
   `git diff <base>..HEAD --stat`, and per-commit `git show --stat <sha>`
   where a message looks doubtful. Confirm the pushed branch and the local
   branch agree (`git status -sb`); if the remote is ahead/behind, say so —
   the check is only meaningful against what reviewers will see.
3. **Check description ↔ diff.**
   - `# What` / `# Why` / `# How` describe the change the diff actually
     makes — no claims about code that isn't in the diff, no significant
     part of the diff left unmentioned in `# What`/`# How`.
   - Staleness: statements invalidated by commits pushed after the
     description was written (renamed flags, dropped files, changed
     approach).
   - `# Manually testing the MR`: instructions still executable against the
     current branch; no CI-enforced checks; no test counts.
4. **Check commit messages ↔ their diffs.** Each commit message describes
   what that commit changes (subject scope matches the touched component);
   no leftover fixup/WIP/squash markers; no message contradicting its own
   diff.
5. **Check template compliance.** Structure per `.claude/mr-template.md`:
   the Linear keyword line (`Closes:`/`Fixes:`/`Contributes:` with an inline
   markdown link), all required sections present and non-placeholder, the
   checklist present. Backport MRs (base `tezosx-athena`) additionally need
   the `Backport of !<id>` line and the `Contributes:` keyword.
6. **Check the changelog.** Layout per `etherlink/.changes/README.md`. A
   fragment `<mr-number>.md` exists in a section directory listed there
   for each changelog the diff concerns, or an empty
   `no_changelog/<mr-number>.md` — never both for the same changelog. Flag
   a fragment that is not named after the MR number, sits in a directory
   that is not a listed section, or contains its own `(!<mr-number>)`
   reference; a missing reference is correct, and a reference to another
   MR is fine. The entry describes the same change as the MR (breaking
   changes flagged if the diff removes or renames user-facing surface).
7. **Check the title.** Matches the description and the dominant component
   in the diff stat.

## Critical rules

- **Never modify anything** — no commits, no pushes, no MR edits, no file
  writes outside reporting. Fixes are the invoker's decision.
- **Report only real disagreements.** Style preferences and rewording
  suggestions are out of scope; a finding must name the two things that
  disagree (e.g. "description says X, diff does Y").
- **Don't block.** If `glab` or the network fails, report the failure and
  what was checked so far; don't retry indefinitely.

## Output Contract

- One-line verdict: `MR !<ID>: consistent.` or
  `MR !<ID>: N inconsistencies.`
- For each finding, one bullet: **where** (description section / commit
  `<short-sha>` / changelog / title) — **what disagrees with what**, with
  the suggested correction in a clause, not a rewrite.
- Anything that could not be checked (missing MR, glab error, remote
  ahead/behind) stated explicitly.
