# Repo, Vercel, Supabase access

At project start, and whenever a task touches the remote, a deploy, a database or a Vercel or Supabase setting.

## Detect and check login

Check the repo before asking.

- Vercel: `.vercel/project.json`, `vercel.json`, a `vercel` script or dependency.
- Supabase: `supabase/config.toml`, a `supabase/` folder, `@supabase/supabase-js` or `supabase` in a manifest.
- GitHub: `git remote -v`.

```sh
command -v gh vercel supabase
gh auth status
vercel whoami
supabase projects list
```

Project uses one and no login or token exists: remind the owner once, give the command, carry on with work that does not need it, list the missing access under Needs you.

- `gh auth status` fails: owner runs `gh auth login`, or exports `GH_TOKEN` in the shell that starts the agent.
- `vercel whoami` fails: owner runs `vercel login`, then `vercel link` in the project folder. Or gives `VERCEL_TOKEN`.
- `supabase projects list` fails: owner runs `supabase login`, then `supabase link --project-ref <ref>`. Or gives `SUPABASE_ACCESS_TOKEN`. Database commands also need `SUPABASE_DB_PASSWORD`.
- Tool missing: owner installs it. Project-local `npx` is fine when the project needs it.

Scope a token to one command through `VERCEL_TOKEN`, `SUPABASE_ACCESS_TOKEN` or `SUPABASE_DB_PASSWORD`. Never `--token` on the command line: it shows in the process list.

```sh
VERCEL_TOKEN=<token> vercel deploy
SUPABASE_ACCESS_TOKEN=<token> supabase db push
```

## Project start: repo and access

1. Read `git remote -v`. No remote or an unclear one: ask for the repo (`owner/name`) in the one batched question.
2. Prove access, do not assume it:
   ```sh
   gh repo view <owner/name> --json nameWithOwner,viewerPermission,defaultBranchRef
   git ls-remote --heads origin | head -5
   ```
3. Needed permission: `WRITE`, `MAINTAIN` or `ADMIN`. Less, or a failure: report it under Needs you with the login command. Do not start work that needs a push.
4. After the owner confirms, record the repo, production branch and preview branch in `## Project context` in `AGENTS.md`, outside the core markers.

## Default branch

GitHub makes the first branch pushed to an empty repo the default. A work branch pushed first (`reskin`, `feat/...`) becomes the default by accident, for example a template cloned, edited on a new branch, then published with `gh repo create` or `git push -u origin`.

- The default branch is `main`, always. Never rename it or run `gh repo edit --default-branch` unless the owner wrote that order.
- New repo, or a template turned into a project: name the local branch `main` (`git branch -M main`), remove the template's remote, push `main` first, then create work branches.
- After the first push, verify with `gh repo view --json defaultBranchRef`. Not `main`: report it under Needs you.
- A branch named after the task (`reskin`, `redesign`) is a work branch. Never the default, never production.

## Preview and production

If the project has both (Vercel, or any staging setup):

- Production branch: the repo default, usually `main`. Preview branch: `preview`. Read the repo first. If it already uses other names, keep them.
- Missing on the remote: create the preview branch from the default branch on GitHub yourself, with the access you proved. Do not ask first.
- With Vercel Git integration, production deploys from the production branch and every other branch builds a preview. Confirm with `vercel project inspect` or the dashboard settings. Do not change deploy settings without the owner.
- After every finished task: commit, push to the preview branch, open or update the PR from preview into production. State the preview URL if the deploy gives one.
- Only a merged PR reaches the production branch.
