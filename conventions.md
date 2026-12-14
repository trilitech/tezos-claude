# Team conventions

Team-level conventions for working on the Octez (Tezos) repository
with Claude Code. Read it on demand when creating commits, opening
MRs, or naming branches.

## Git commits

Use `--author="<CLAUDE_COMMIT_AUTHOR>"` (set in `CLAUDE.local.md` at
the Octez checkout root). If not set, fall back to the committer
identity (do not pass `--author`).

## Project management

Issues and cycles are tracked in Linear. The Linear plugin is enabled
in `.claude/settings.json`; ask Claude to install it if it is not
active.

## Merge requests

Every MR must link a Linear issue with estimation, cycle, team, and
owner set. Default cycle is current; default owner is the committer.
Ask the engineer for the estimation, team, and project before creating
the MR. When an MR already exists, verify the linked issue reflects
the latest branch state before pushing.

The description must follow `.claude/mr-template.md` — read it when
creating or updating an MR, not before. The Linear issue line starts
with a Linear integration keyword (`Closes:`, `Fixes:`, or
`Contributes:`) followed by an inline markdown link with the Linear
ID as label — e.g. `Closes: [L2-1324](https://linear.app/tezos/issue/L2-1324/...)`.
Linear's GitLab integration parses these keywords and updates the
issue automatically on MR merge:

- `Closes:` / `Fixes:` — the MR fully resolves the issue; merging
  transitions the issue to Done.
- `Contributes:` — the MR contributes to the issue (partial work,
  follow-up, related change). The issue stays open after merge.

**Ask the engineer for help to tick the checklist if needed.**

### Description conventions

Layout (metadata block, sections, blank-line spacing) is defined by
`.claude/mr-template.md`. Content rules:

- **`# What` and `# Why` stay high-level.** Reviewers should be able
  to scan them; don't restate the diff.
- **`# Manually testing the MR`** — do **not** include checks CI
  already enforces (`make fmt`, `make check-linting`,
  `make -f etherlink.mk check`, etc.). Do **not** state test counts
  ("N tests pass") — they go stale on rebase.

## Changelog

Every MR must add a file entry to the relevant `.changes/*` subfolder (find the
one closest to the component being modified) with the name being the
MR number on Gitlab. So first you need to create the MR on Gitlab
get the number and use it for the changelog entry.

`etherlink/.changes/README.md` is the source of truth for the layout:
the fragment is `etherlink/.changes/<changelog>/<section>/<mr-number>.md`,
and an MR that needs no entry adds an empty
`etherlink/.changes/<changelog>/no_changelog/<mr-number>.md` instead.
Check the fragment with
`etherlink/scripts/changelog.sh <changelog> check <mr-number>`.

Each entry must:

- **Not write its own `(!<id>)` reference.** The file name carries the
  MR number; the reference is appended to every bullet when the release
  is assembled, and `changelog.sh check` rejects a fragment that spells
  it out. Referring to *another* MR in the text is fine.
- **Be descriptive and flag breaking changes explicitly.** Describe
  what changed from the user's perspective, not which file moved. If
  the change is breaking (removed/renamed CLI flag, RPC schema bump,
  on-disk format change, default behavior change), call it out in the
  line itself — consumers skim release notes and rely on the wording
  to notice.
- **Record cross-component version constraints at the release/version
  header, not only in a bullet.** When a release introduces an
  incompatibility with another component (e.g. an Etherlink kernel
  that requires EVM node ≥ X.Y, a node release that drops support for
  an older baker), state the required peer version in the version
  section so operators and releasers can gate upgrades on it without
  reading every bullet.

## Post-push MR consistency check

After pushing a branch (directly with `git push` or indirectly via
`.claude/scripts/glab-mr.sh`), launch the `mr-consistency` subagent on
that branch to verify the MR still matches what was pushed: description
vs. actual diff, commit messages vs. their changes, template structure,
Linear line, and changelog entry.

- Run it as a background subagent — do not block on it; surface its
  findings to the engineer when they arrive.
- If the subagent reports no MR for the branch, nothing to do — the
  check applies once an MR exists (including the push performed by
  `glab-mr.sh create`).
- Findings are reported, not auto-fixed. Propose fixes to the engineer;
  only apply them when asked.

## Backporting to the tezosx release (`tezosx-athena`)

The tezosx release ships from the `tezosx-athena` branch, **not** from
`master`. A change merged to `master` is **not** in the tezosx release
until it is backported there. Backport only when the change is meant to
ship in tezosx — this is a per-MR decision by the author/reviewer, not
automatic.

Mechanism: **a separate cherry-pick MR targeting `tezosx-athena`**,
opened after the original MR merges to `master`.

1. After the source MR merges, cherry-pick its commits onto a branch
   off `tezosx-athena` (e.g. `<CLAUDE_BRANCH_PREFIX>@backport-<topic>`).
2. Resolve conflicts against the older branch state; keep the cherry-pick
   focused on the backported change (no unrelated drift).
3. Open the backport MR with `glab-mr.sh create <body-file> --base tezosx-athena`
   (see § `glab` usage). Reference the original MR in the description
   (`Backport of !<id>`) so the two are linked.
4. The backport carries its own changelog entry and links the same
   Linear issue with `Contributes:` (the original MR already `Closes:`
   it).

If a merged MR should be in tezosx but has no backport MR yet, flag it
rather than assuming it will be picked up automatically.

## Repository hosting

All development happens on `nomadic-labs/private/tezos` (GitLab). Never push branches or open MRs on `tezos/tezos`: its `master` is a mirror of the private repo's `master`, maintained by other tools. Use the `glab` CLI; ask the engineer to
install it if missing.

### `glab` usage

- **Creating or updating an MR.** Write the description to a body
  file at `/tmp/claude-mr-body-<id>.md` (the prefix matches the
  scoped allowlist rule) and run `.claude/scripts/glab-mr.sh`:
    - Create: `glab-mr.sh create <body-file> [--title T] [--base B] [--repo R]` — pushes the current branch to the local remote pointing at `nomadic-labs/private/tezos` (any name; override with `CLAUDE_MR_REMOTE`), then opens the MR on `nomadic-labs/private/tezos` with `--head`.
    - Update: `glab-mr.sh update <mr-id> <body-file> [--repo R]` — replaces the description.

  The script wraps the `-R` / `--head` / body-file conventions. The team-shared `.claude/settings.json` allowlist covers both the script invocation and the body-file write under `/tmp/claude-mr-body-*` for all contributors. Do not use inline heredocs: `<<'EOF'` mangles bodies that contain backticks (the fix is *not* to escape them — single quotes preserve `\`` literally, leaving backslashes in the rendered description).
- **Reading JSON output.** Use `jq -r '.field'` on
  `glab ... --output json`. Do not invoke `python3 -c` for ad-hoc
  parsing.
- **Cross-fork pitfall.** Always pass `--head nomadic-labs/private/tezos`
  to `glab mr create` (the script does). The project is a fork of
  `tezos/tezos`, so without `--head` glab may resolve the source
  project to a different project than the one the branch was pushed
  to, and the MR ends up pointing at a non-existent branch.

## Branch naming

`<CLAUDE_BRANCH_PREFIX>@<description>` — prefix set in
`CLAUDE.local.md` at the Octez checkout root (e.g.
`alice@fix-ic-reset`).
