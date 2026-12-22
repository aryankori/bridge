# Bridge

When two AI coding agents change the same file on different Git branches, Bridge checks which side has code-owner sign-off.

[![CI](https://github.com/aryankori/bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/aryankori/bridge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

`bridge resolve` compares two branches or worktrees, reads `CODEOWNERS` and the commit signatures, and prints a verdict for every file that both sides changed. The exit code lets a script or CI job act on it. It works on plain Git history, so it does not matter which agent (Claude Code, Codex, Gemini CLI, OpenCode or a person) made the commits.

Website: https://bridge-rho-wine.vercel.app

## Why it exists

Running several coding agents in parallel worktrees is easy. Deciding whose version of a file wins is not. Git reports a merge conflict, but it does not say which side was approved by someone who owns that code. `CODEOWNERS` already records who owns what, and signed commits already record who approved a change. Bridge puts the two together before the merge.

## Sample output

A real run. Two agents changed `src/app.ts`, which belongs to `@alice`. Nobody signed anything, so neither side wins:

```text
$ node dist/bin/bridge.js resolve agent-a agent-b
bridge resolve: BLOCKED_CONFLICT
Left:   agent-a (5694149), 1 commit, 1 file changed
Right:  agent-b (ce821a9), 1 commit, 1 file changed
Merge base: cad193f
Authority source: CODEOWNERS at merge base
Policy: owner signature required for owner standing

Findings (1):
  src/app.ts
    Status: BLOCKED_CONFLICT (NO_STANDING)
    Owners: @alice (rule "src/", line 1)
    Left  [agent-a]: NON_OWNER  alice@example.com  sig N  commit 5694149
    Right [agent-b]: NON_OWNER  bob@example.com  sig N  commit ce821a9
    Action: Neither side has owner standing. Request a review from @alice.

Files changed on one side only: left 0, right 0.
This plan is an effective directive derived from CODEOWNERS and commit signatures. It is not a claim of objective truth.
```

The same branches again, now with a file that maps `@alice` to an email address, and unsigned commits accepted:

```text
$ node dist/bin/bridge.js resolve agent-a agent-b --identities identities.json --allow-unsigned
bridge resolve: PERMITTED_WITH_OVERRIDE
...
    Action: Keep the agent-a version. Discard the agent-b change to this file.
```

## Install

Requirements: Node.js 20 or newer, Git, and [pnpm](https://pnpm.io/). Bridge is not published on npm.

```sh
git clone https://github.com/aryankori/bridge.git
cd bridge
pnpm install
pnpm build
```

## Usage

Run it inside the repository you want to check, or pass `--repo`:

```sh
node dist/bin/bridge.js resolve ../worktree-agent-a ../worktree-agent-b
node dist/bin/bridge.js resolve agent-a agent-b --repo ../my-project --json --identities identities.json --trusted main
```

| Option | Meaning |
|---|---|
| `--repo <dir>` | Repository to read (default: current directory) |
| `--identities <file>` | JSON map from CODEOWNERS handles or teams to emails or signing principals, for example `{ "@alice": ["alice@example.com"] }` |
| `--trusted <ref>` | Read CODEOWNERS from this revision, and block when the merge base is not on it |
| `--allow-unsigned` | Accept owner-authored commits without an owner signature (the author email is not verified) |
| `--json` | Print the plan as JSON |

### Verdicts and exit codes

| Status | Condition | Exit code |
|---|---|---|
| `PERMITTED` | No file changed on both sides, or both sides have the same content | 0 |
| `PERMITTED_WITH_OVERRIDE` | Only one side has owner standing, so that side wins | 0 |
| `AMBIGUOUS` | Both sides have owner standing, or no rule names an owner | 2 |
| `BLOCKED_CONFLICT` | Neither side has owner standing, a signature is bad or made by a revoked key, a branch changes CODEOWNERS, or the merge base is not on the `--trusted` ref | 3 |

Usage errors and Git errors exit with 1.

### What counts as sign-off

- For each file and each side, Bridge looks at the newest commit that produced the current version of that file.
- That commit needs a good signature by a key tied to an owner. For SSH, that is the principal in your allowed-signers file. For OpenPGP, it is a user ID that your keyring marks valid.
- An owner's author email alone is not enough, because anyone can set it.
- Only committed work is compared. Uncommitted changes in a worktree are ignored.
- Use `--trusted main` when agent branches may share commits that are not on your protected branch.
- Histories with more than one merge base are refused.

## Also in this repository

- **Library code** in `src/core`: an agent registry, a router that picks an agent by capability, and a typed package for handing work from one agent to another, with secret scrubbing and path checks.
- **Adapters** in `src/adapters` that find and talk to the Claude Code, Codex, Gemini CLI and OpenCode command line tools.
- **Research** on conflicting instructions between agents: a [paper draft](paper/README.md), the [thesis](docs/research/bridge-thesis-v2.md) and the [post-pilot review](docs/research/exp-005-post-pilot-review.md). The live agent pilot is inconclusive: 25 of 60 planned trials have a scored record, and the automated scorer has known defects.

## Project structure

```text
src/effective-directive/   bridge resolve: CODEOWNERS, signatures, verdicts
src/bin/                   command line entry point
src/core/                  registry, router, events, work transfer
src/adapters/              Claude Code, Codex, Gemini CLI, OpenCode
src/transport/             JSON-RPC and stdio transports
tests/                     Vitest tests
research/experiments/      benchmarks and their data
paper/                     LaTeX source of the paper draft
docs/                      research notes, decisions, security notes
```

## Tests

```sh
pnpm test
```

This runs 220 tests. `pnpm test:coverage` also enforces 100% coverage on the `bridge resolve` modules. CI runs type checks, lint, tests and the build.

## Tech stack

- TypeScript (ES modules) on Node.js 20 or newer
- tsup for the build, Vitest for tests, ESLint and Prettier

## Status

active. `bridge resolve` works from a source build. The adapters and the router are library code only: there is no command for them yet.

## Licence

MIT, see [LICENSE](LICENSE).
