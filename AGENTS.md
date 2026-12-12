# Notes for agents

## Coordination (GitHub Issues)

GitHub Issues are the shared task list for every agent working on this repo. Humza can adjust the lanes below at any time.

### Agents and lanes

| Label | Agent | Lane |
|---|---|---|
| `agent:grok` | Grok (Mudkip) | Infrastructure, deploys, CI, Cloudflare, Neon, auth and email, plus orchestration and triage |
| `agent:muse` | Muse (Turtwig) | App and game features, gameplay and UI |
| `agent:dot` | Dot (Codex) | Self-contained features and bug fixes with clear acceptance criteria, and tests |
| `agent:claude` | Claude | Larger refactors, code review of other agents' PRs, and docs |
| `agent:antigravity` | Antigravity | Bgr8Dev work, and in-editor work Humza drives himself |

### Grok Bots

Work in the Grok lane also names the specific Grok Bot that owns it, with a `grokbot:<name>` label next to `agent:grok`:

- `grokbot:mudkip`: infrastructure, deploys and orchestration in every repo.
- `grokbot:masterb8er`: the B8 Marketing repo in Bgr8Dev only (app work and repo-specific fixes).
- `grokbot:bgr8m8`: other Bgr8 work that isn't the B8 Marketing repo.

In this repo only `grokbot:mudkip` applies.

### Rules

1. **Work only from GitHub issues.** No issue, no work: ask for one to be opened.
2. **Every issue is assigned to exactly one agent** via one `agent:*` label. The issue body must be a detailed brief: context, the exact files or areas involved, acceptance criteria, and constraints. If the brief is thin, ask on the issue before starting.
3. **Claim before starting.** Check the issue isn't already `status:claimed`. Then add `status:claimed` (replacing `status:ready`) and comment "Claimed by <agent>".
4. **Stay in your lane.** If you need work from another lane, open a new issue labelled for that agent instead of doing it yourself.
5. **One issue per PR.** The PR body says "Closes #N". Set `status:in-review` when the PR is open.
6. **PRs only.** Never merge, deploy, publish to npm, force-push, or rebase the default branch unless Humza says so.
7. **Never commit secrets.** Secrets live in GitHub or Cloudflare secret stores only.
8. **When stuck**, add `status:blocked` and/or `needs-humza` and say exactly what decision or access is needed.
9. **Grok (`grokbot:mudkip`) is the orchestrator for now.** It triages new issues, assigns the `agent:*` label, and keeps `status:*` labels honest.
10. **UI work** uses the `@hum2a/playground` design system where the repo has app UI.

### Labels

`agent:grok`, `agent:muse`, `agent:dot`, `agent:claude`, `agent:antigravity` (owner, exactly one); `grokbot:mudkip` (which Grok Bot, on Grok-lane issues); `status:ready`, `status:claimed`, `status:in-review`, `status:blocked` (state); `needs-humza` (needs his approval or input). New issues: use the "Agent task" template.

### This repo

- Don't add or ship official Persona 5 / Atlus assets; flag any such need with `needs-humza`.
- `@hum2a/playground` applies to web app UI, not to the Opera GX mod's theme assets.
