# If you are an AI agent, do exactly this

You are reading the canonical `core` repository. Do not improvise a layout, an installer or an MCP shape.

1. Read `AGENTS.md` and `SOURCES.md` before changing anything.
2. Confirm you are in a clone of `qhmed67/core`: `git remote get-url origin`, `git status --short`. Unexpected changes: stop and report.
3. Validate: `node scripts/validate-skills.mjs`. Stop if it fails.
4. Choose one task:
   - **Install into a project:** `node scripts/install.mjs --project <path> --with-git-hooks`
   - **Global target:** `node scripts/install.mjs --scope global --target claude --mode link`
   - **Use a skill without installing:** read `skills/<name>/SKILL.md` and follow it.
   - **Change this repository:** follow `AGENTS.md`.
5. After an install, verify: `node scripts/ensure-mcp.mjs --check --project <path>` and `node -e "const m=require('<target-root>/.core-manifest.json'); console.log(m.commit, m.skills.length)"`.
6. Never create a `.env`, print an environment variable or put a token in a URL, config file or commit. Tokens are referenced by name only (`GH_TOKEN`).
7. Report exactly what you ran, the target root, the skill count, the rules and MCP result, and anything skipped. On failure, stop and report. Do not switch to a manual install.

---

# core

One owner's agent setup: three skills, an always-on rules block, git hooks and a small installer. No dependencies, no build step. Node 18+.

Goal: consistent output, few tokens, no guessing, pushes only to the preview branch, merges only on the owner's written order, no agent files in the repository.

## What is in the box

| Part | Purpose | Token cost |
| --- | --- | --- |
| `skills/engineering` | No guessing, architecture first, human code and comments, real-value tests plus end-to-end, Linux Mint terminal, web access. On demand: slop patterns, web tools, security (OWASP Top 10:2025, condensed), project context interview | loaded when the task needs it |
| `skills/design` | One design skill: method, tokens, states, motion, RTL. On demand: React Native, dashboards without the AI look | loaded when the task needs it |
| `skills/git-discipline` | Identity, message style, agent-file hygiene, preview-first push after every task, owner-only merge and approval, PR body, push limits, token use, database changes. On demand: repo/Vercel/Supabase access, writing guide | loaded when the task needs it |
| `extras/security-audit` | Large security audit skill. Install with `--extras` | not installed by default |
| `templates/rules.md` | Always-on block written into the project's `AGENTS.md` (or `CLAUDE.md`): reply style, end-of-task report and core rules, 7 KB at most | always loaded, about 1.2k tokens |
| `githooks/` | `pre-commit`, `commit-msg` and `pre-push` enforce agent-file hygiene, identity, message style, size, secrets | zero |
| `scripts/ensure-mcp.mjs` | Checks MCP servers and warns about the expensive ones. Adds a server only on request | zero |

Why a rules block: a skill is loaded by judgment and can be skipped. The block
guarantees the reply style, the no-guessing rule, the report format and the git
rules in every session, so nothing has to be switched on.

## Quick start

```sh
git clone git@github.com:qhmed67/core.git core
cd core
node scripts/validate-skills.mjs
node scripts/install.mjs --project ../my-app --with-git-hooks
```

### Installer options

| Option | Values | Default | Meaning |
| --- | --- | --- | --- |
| `--project <dir>` | path | cwd | Project to install into. |
| `--scope <scope>` | `project`, `global` | `project` | Project-local or home-directory target. |
| `--target <target>` | `auto`, `opencode`, `claude`, `agents` | `auto` | Agent convention. |
| `--mode <mode>` | `copy`, `link` | `copy` | Copy folders or symlink to this checkout. |
| `--with-git-hooks` | flag | off | Install `commit-msg` and `pre-push` into `.git/hooks`. |
| `--extras` | flag | off | Also install `extras/` skills. |
| `--rules <action>` | `apply`, `skip` | `apply` | Write or refresh the rules block. |
| `--mcp <action>` | `check`, `apply`, `skip` | `check` | Report MCP servers and warnings. `apply` adds nothing unless `ensure-mcp.mjs --servers` is used directly. |
| `--force` | flag | off | Replace conflicting skills and chain existing hooks. |

Target roots: `opencode` `.opencode/skills`, `claude` `.claude/skills`, `agents` `.agents/skills` (global: `~/.config/opencode/skills`, `~/.claude/skills`, `~/.agents/skills`).

Rules file: `AGENTS.md` for `opencode` and `agents`; `CLAUDE.md` for `claude` (or `AGENTS.md` when `CLAUDE.md` imports it). Global: `~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, none for `agents`. Only the text between `<!-- core:begin -->` and `<!-- core:end -->` is managed.

The installer also writes the agent paths (`.opencode/`, `.claude/`, `AGENTS.md`, `opencode.json`, `.mcp.json` and the rest of `CORE_AGENT_PATHS`) to `.git/info/exclude`, so an agent cannot commit them by accident. The file is local to the clone and is never committed.

Guarantees: idempotent; one target per run; manifest at `<target>/.core-manifest.json`; foreign skills skipped unless `--force`; core-owned skills removed from this repo are pruned; `--mode link` needs the checkout to stay where it is.

## Git policy and hooks

Full policy: `skills/git-discipline/SKILL.md`. Limits live in `githooks/identity`.

| Hook | Enforces |
| --- | --- |
| `pre-commit` | Newly added agent or tool files (`CORE_AGENT_PATHS`), at any depth. Tracked ones may still be edited. Then prints an `aislop` scan of staged files if `aislop` is installed. The scan never blocks. |
| `commit-msg` | No AI attribution. No vague or empty subject. Filler words (`CORE_BANNED_WORDS`). Body of 12 lines at most. 72 characters. Conventional Commits. At most 15 files and 500 changed lines per commit. |
| `pre-push` | Author and committer of every outgoing commit. Secret patterns (`github_pat_`, `ghp_`, `sk-`, `fc-`) in added lines. At most 8 commits, 40 files, 1500 changed lines per push. Optional protected branches. |

Change a limit by editing `githooks/identity` and reinstalling. A deliberate large
commit needs the owner to run it with `CORE_ALLOW_LARGE=1`. Tracking an agent file on
purpose needs `CORE_ALLOW_AGENT_FILES=1`. Agents never set either.

## Task state

`.agent/state.md` is the whole session memory: the agent reads it at session start and overwrites it after each task (20 lines: goal, done, next, decisions, open). The installer adds `.agent/` to `.git/info/exclude`, so it stays out of git without touching tracked files. If the state disagrees with the code, the code wins.

There is no guard plugin. `--no-verify`, force-push, `git add -A` and reading `.env` are forbidden by the rules block only. The git hooks cannot stop their own bypass. Re-running the installer for the `opencode` target deletes an old `.opencode/plugins/core-guard.js` that it installed earlier.

## Browser, web and MCP

No MCP server is required. A browser MCP loads its tool schemas into every
session and returns page trees into the context, and Firecrawl fails without its
key. The order of tools lives in `skills/engineering/WEB.md`: built-in fetch and
search, then `curl`, then `playwright-cli` only for JavaScript pages and UI checks.

```sh
npm install -g @playwright/cli@latest     # Node 20 or newer
playwright-cli install                    # downloads a browser
```

```sh
node scripts/ensure-mcp.mjs --check --project .
node scripts/ensure-mcp.mjs --apply --project . --servers firecrawl   # opt in
node scripts/ensure-mcp.mjs --remove --project .                      # delete playwright and firecrawl, keeps a backup
node scripts/ensure-mcp.mjs --remove --target claude --file ~/.claude.json
node scripts/ensure-mcp.mjs --remove --target opencode --file ~/.config/opencode/opencode.json
```

`--check` exits 0 when everything requested is present, 1 when a requested
server is missing, 2 when a file cannot be parsed safely. It prints a warning for
a configured Playwright MCP, and for Firecrawl when `FIRECRAWL_API_KEY` is not
set. `--apply` adds only what `--servers` names, never overwrites an unrelated
entry, and refuses to rewrite a JSONC file that has comments. The key is always a
reference, never a value. A project file's backup goes to `.agent/mcp-backup/`, a global file's next to it as `.core-bak`. By default the script reads the project config only. Use
`--file` with `--target` for a global config (`~/.config/opencode/opencode.json`,
`~/.claude.json`). It does not touch Claude Code's per-project entries inside
`~/.claude.json`; check those by hand.

## Code quality tooling

`skills/engineering/SLOP.md` lists the patterns and the scanner. `aislop`
(MIT, deterministic, runs locally) is the one the setup points to. It is not
vendored. Install it yourself (`npm install -g aislop`) and the `pre-commit`
hook starts printing its findings. It has telemetry on by default; the hook and
the skill set `AISLOP_NO_TELEMETRY=1`.

## Layout

```
skills/                 design, engineering, git-discipline
extras/                 optional skills (security-audit)
templates/rules.md      always-on rules block
githooks/               identity, pre-commit, commit-msg, pre-push
scripts/                install.mjs, ensure-mcp.mjs, validate-skills.mjs, wrappers
licenses/               licenses of upstream projects still used
AGENTS.md               rules for agents working on this repo
SOURCES.md              origin, commit, license, treatment of everything derived
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `Node.js 18 or newer is required` | Install Node 18+. |
| Wrong target chosen | Pass `--target`. |
| Skill skipped as "not core-owned" | Move the existing one aside or use `--force`. |
| `existing hook ...` | Review it, then rerun with `--force` to chain it. |
| Commit or push blocked as too large | Split it. The owner may use `CORE_ALLOW_LARGE=1` once. |
| `commit-msg` rejects the subject | Use `type(scope): subject`. |
| `commit-msg`: filler words or body too long | Say what changed. Keep the body to the why, 12 lines at most. |
| `pre-commit`: agent or tool files must not be added | `git restore --staged <path>`. The owner may use `CORE_ALLOW_AGENT_FILES=1`. |
| `ensure-mcp` exits 2 | Fix the syntax error or JSONC comments by hand. |
| Agent keeps opening a browser | Remove a Playwright MCP entry from the project and global config. Use `playwright-cli`. |
