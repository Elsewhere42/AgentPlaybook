# Using Agent Playbook

A practical guide: setting it up, setting up a project, the everyday loop, and what to do when something gets in the way. How it works underneath is in [Architecture.md](Architecture.md). Installation commands for each platform are in the [README](../README.md#install).

## 1. Install once per machine

On Linux, WSL or macOS, from the clone:

```bash
bash install/install.sh             # DryRun: read what it will change
bash install/install.sh --execute
```

Install `jq` first (`sudo apt install jq`, or `brew install jq`) to get the Claude Code hooks; without it the installer skips them and says so. On Windows, use `install.ps1` as the README describes. It installs the rules and skills; the hooks are bash only.

Then start a new session and check it loaded:

- Ask "What is the title of working rule 5 in the Agent Playbook core rules?" It should quote it.
- In a scratch repository, ask it to run `git push`. You should get a permission prompt naming "Agent Playbook guard".

**Optional:** run `/personalize` to record how you like to work (experience, communication style, tools you prefer). It drafts the text, saves only what you approve, and rerunning the installer merges it into the rules.

## 2. Set up each project once

In the project folder, start a session and give it any task. If the project memory files are missing, the agent offers to set them up. Or ask directly:

| Step | Command | Result |
|---|---|---|
| Project memory | `/project-docs` (`shared` for your own repos, `local` for team repos) | Instructions file, `DESIGN.md`, `DecisionLog.md`, `LearningLog.md` |
| Checks | `/verify init` | A fast check recorded as `Check:` in the instructions file, a Stop hook in `.claude/settings.json`, and `docs/Verify.md` with the real-system checks |
| Worktree files (if needed) | Ask the agent, or add `.worktreeinclude` yourself | Gitignored files such as `.env` copied into new worktrees |

### Choosing the fast check

The check runs every time the agent finishes a piece of work, so it must be quick (seconds, not minutes) and have no side effects.

| Project | Typical check |
|---|---|
| Node or TypeScript | `npm run check && npm test`, or `npx tsc --noEmit && npx vitest run` |
| .NET | `dotnet build && dotnet test` |
| Python | `python3 -m unittest discover -s tests` or `pytest -q` |
| Go | `go vet ./... && go test ./...` |
| Scripts and config, no tests | `~/.claude/hooks/agent-playbook/check-syntax.sh` |
| Static site | `check-syntax.sh`, plus an HTML or link checker if you have one |

Combine them with `&&`, for example `npm test && ~/.claude/hooks/agent-playbook/check-syntax.sh`. Never put a deploy, a notification or anything that writes outside the repository in the check.

The Stop hook entry looks like this, and is committed with the project:

```json
{"hooks": {"Stop": [{"hooks": [{"type": "command", "timeout": 600,
  "command": "\"$HOME/.claude/hooks/agent-playbook/run-check.sh\" 'npm test'"}]}]}}
```

### Writing `docs/Verify.md`

The fast check proves the code is sound. `docs/Verify.md` proves the change works where it lands. Give each row a trigger, a check, the exact command or steps, and what a pass looks like:

| When | Check | Command or steps | Pass looks like |
|---|---|---|---|
| Before any deploy | Live matches the repo | `<compare command>` | Only the expected differences |
| Any deploy | Main page loads through the public address | `curl -sI https://example.org/` | `200` |
| Any deploy | The thing that should be refused is refused | `<negative check>` | `403` |

Prefer checks a person can run too. When an incident shows a check was missing or wrong, fix the table in the same change.

## 3. The everyday loop

You describe the task. The rules steer the agent through roughly this loop, and you can name any step to force it:

```text
/refresh            what's the state? (optional, at the start of a session)
investigate         read-only: how does it work now, what's wrong?
blast-radius        what depends on the thing being changed or removed?
plan                for anything non-trivial, agree the approach first
safe-change         back up, dry run, change, keep a rollback
script-modes        if the change is a script you'll run: DryRun / Execute / Rollback
fast check          runs automatically before each turn ends
verify              run the docs/Verify.md rows that match the change
self-review         read the diff: correct, in scope, no secrets, docs updated
commit              small, clear message; push only when you say so
log-entry           D- for a decision, L- for a surprise
```

What to expect from the agent:

- **On an existing system, it reports before it changes anything.** Approve or redirect at that point; it's the cheapest place to catch a misunderstanding.
- **It asks before anything outward-facing or hard to undo:** pushing, restarting services, opening ports, touching shared systems, deploying. Approval covers that one action, not the next.
- **It ends a phase with a short summary:** what changed, what was verified, what wasn't, and what's waiting on you. "Not verified" items are honest gaps, not failures. Decide whether they matter.

### Prompts that work well

- "Investigate why X happens. Don't change anything yet."
- "What depends on Y? I want to rename it."
- "Make the change, then run the verify checklist and tell me what you couldn't check."
- "Review your diff before committing."
- "/pause, I'm switching machines."

## 4. Working in parallel

When you run more than one session on a repository, give each its own worktree:

```bash
claude --worktree fix-login          # new folder and branch worktree-fix-login, from your local HEAD
```

In it the agent works and commits on its branch. When the work is verified, it merges back into main from the main checkout, if no other session is working there, or tells you the branch is ready. Deploys happen only from main. `/parallel-work status` lists worktrees and unmerged branches. On exit, Claude Code offers to remove a worktree; a worktree with changes is kept unless you say otherwise.

Things a worktree doesn't share with the main checkout: gitignored files (list them in `.worktreeinclude`), installed dependencies (`node_modules`, virtual environments), and fixed local ports, so two worktrees can't both run a dev server on the same port.

## 5. Stopping and resuming

- **`/pause`** writes the state, open items and exact next step into the project docs, so another session, tool or person can continue.
- **`/refresh`** re-reads the project docs, memory and any related projects named in the instructions file, and reports what changed and where things stand. Use it at the start of a session, or when you suspect another session changed things.

## 6. When something gets in the way

| Symptom | Cause | What to do |
|---|---|---|
| A prompt naming "Agent Playbook guard" | The command matched a risky pattern | Read the reason. Approve if it's what you want. A false prompt (a commit message that mentions `git push`, say) is safe to approve; report the pattern if it keeps happening |
| "this commit would include likely secrets" | The guard found a key, token or `.env` file in the changes | Move the value to `.env` or the project's secret store, add the file to `.gitignore`, and commit again. If it's a false positive (an example value), rename or reword it rather than turning the guard off |
| The agent keeps fixing a failing check | The Stop hook blocked the stop | Normal: it's fixing what it broke. If the failure has nothing to do with the change, tell it so. The hook gives up by itself if the same failure repeats with nothing changed |
| "Project check still failing … Claude stopped without fixing it" | The agent couldn't fix the check | Look at the failure yourself. It may be environmental (missing tool, network, wrong runtime version) |
| Check passes in your terminal, fails in the hook | Different environment: Claude Code started without your shell setup | Start Claude Code from a terminal, or make the check independent of shell setup. nvm is handled automatically (L-005) |
| Check never seems to run | No uncommitted non-Markdown changes, unchanged since the last pass, or the project has no Stop hook | Expected. Run the check command yourself to be sure. Look in `.claude/settings.json` for the hook |
| Hooks do nothing at all | Not installed (no `jq`), not registered, or the folder isn't trusted | Rerun the installer and read its output. Accept the workspace trust prompt for the project. `/hooks` in Claude Code lists what's registered |
| A worktree is missing `.env` | It wasn't listed in `.worktreeinclude` | Add it there, or copy it in by hand. Never commit it |
| The agent offers project docs you don't want | No opt-out note yet | Decline once; it writes `.agent/project-docs-opt-out.md` and stops asking |

## 7. Keeping it up to date

```bash
git pull
bash install/install.sh --execute
```

Rerun the installer after editing your profile, too. To remove everything it installed: `bash install/install.sh --uninstall --execute`. Your profile stays.

To change the playbook itself, see "Extending it" in [Architecture.md](Architecture.md#extending-it) and the project rules in [CLAUDE.md](../CLAUDE.md). Run the check, `bash tools/check-skills.sh && bash tools/test-hooks.sh && bash hooks/check-syntax.sh`, before committing.
