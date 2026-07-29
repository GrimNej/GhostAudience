# IBM Bob Evidence Standard

IBM Bob was the primary development tool. All evidence below reflects real work and
is grounded in the public git history of this repository.

## Evidence Categories and Status

| Category | Status | Evidence location |
|---|---|---|
| Architecture review | Complete | `docs/BOB/README.md`, commit `2c0a367` |
| Repository bootstrap | Complete | Commit `2c0a367` (195 canonical files) |
| Core domain implementation | Complete | Commits `5ebfd8d`, `f40b8da`, `c46da81` |
| No-hindsight engine implementation | Complete | Commits `f40b8da`, `6ee5cc7` |
| Test generation | Complete | Commits `c46da81`, `aeda4e0`, `fe38eb0` |
| Debugging | Complete | Commits `6fdd3d2`, `7f23c55`, `d90035e`, `76c75b4`, `37342d1` |
| Security review | Complete | Commits `b6e9ef6`, `153a624` |
| Accessibility review | Complete | Commits `c46da81`, `5ebfd8d` |
| Deployment verification | Complete | Commits `9011f02`, `e4c74af`, `f7347d9` |
| README authoring | Complete (git notes) | Commits `ae1b7fb`, `8a860fb`, `29ab96a` |
| Submission documentation | Complete | Commits `ec1d957`, `9892c22` |
| Final audit | Complete | Commit `153a624` |

## Git-Embedded Tool-Call Provenance Records

IBM Bob writes its own tool-call records as git notes at the time each session
commits. These notes are not added retrospectively — they are written by the tool
during the session and committed alongside the code.

Three git note commits are present in this repository:

### Note `b072956` — annotates commit `ae1b7fb`

Records 32 `write_file` operations on `README.md`. This is the session where Bob
wrote the full public README, including the problem statement, how-it-works
explanation, architecture section, features table, usage guide, tech stack, and
delivery status. Each operation is recorded with start line, end line, file URI,
repository name, branch, and UTC millisecond timestamp.

```bash
git show b072956
```

### Note `9c652cb` — annotates commit `8a860fb`

Records 1 `apply_diff` operation on `README.md`. This is the session where Bob
polished the badge layout in the rebuilt README.

```bash
git show 9c652cb
```

### Note `c472ddd` — annotates commit `29ab96a`

Records 29 `write_file` operations on `README.md`. This is the session where Bob
rewrote the README in plain conversational English, restructuring the problem
statement and solution sections into the published human-voice copy.

```bash
git show c472ddd
```

## Session Evidence Record

Each of the nine Bob development sessions is documented in detail in
[`docs/BOB/SESSIONS.md`](../BOB/SESSIONS.md). Session records include:

- date;
- IBM Bob mode (Agent);
- task objective;
- key work performed;
- files changed;
- tests added or verified;
- defects discovered and fixed;
- resulting commit hashes.

## Truthfulness Rules

- No evidence in this record is fabricated.
- All commit hashes reference real commits in the public repository.
- All git notes reference real note commits that can be inspected with `git show`.
- No token counts, Bobcoin totals, session percentages, or invented screenshots
  are claimed.
- All work described was performed by IBM Bob, not by another tool.
- The final README and video summarize Bob's real contribution.
- Supporting tools (IBM watsonx.ai, Cloudflare Workers AI) are runtime providers,
  not development tools. They are correctly described as runtime technologies.

## Verification Steps for Judges

Any judge or evaluator can independently verify IBM Bob's involvement:

1. Clone the repository.
2. Run `git log --all --oneline` to see the complete commit history.
3. Run `git show b072956`, `git show 9c652cb`, and `git show c472ddd` to read
   Bob's own tool-call provenance records from the three annotated sessions.
4. Read `docs/BOB/SESSIONS.md` for the full narrative of each development session.
5. Compare the `createdAt` timestamps in the git notes against the commit dates —
   they are consistent with the development timeline recorded in `docs/DEVELOPMENT_LOG.md`.
