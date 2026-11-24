# Architecture

How Agent Playbook works: what its parts are, where each one lives once installed, and what happens during a session. For the file inventory see [DESIGN.md](../DESIGN.md), for the reasons behind each choice see [DecisionLog.md](../DecisionLog.md), and for day-to-day use see [Guide.md](Guide.md).

## The idea

A coding agent starts every session knowing nothing about how you like to work. Agent Playbook gives it that knowledge, then makes the parts that matter most hard to skip:

1. **Rules** tell the agent how to behave: investigate first, back up, preview, verify, ask before risky actions. They're always loaded.
2. **Skills** hold the longer procedures behind those rules, loaded only when a task needs one.
3. **Project memory** keeps each repository's state in plain files, so any session or tool can pick up where the last one stopped.
4. **Hooks** (Claude Code only) enforce a few rules mechanically, so they hold even when the agent forgets them or the permission mode would let a command through.

Everything is plain text: Markdown for rules, skills and memory, bash for hooks and the Linux installer, PowerShell for the Windows installer. There is no service, database or network dependency.

## Layers

```mermaid
flowchart TB
  subgraph repo["Agent Playbook repository (one source)"]
    core["instructions/core.md<br/>always-on rules"]
    skills["skills/&lt;name&gt;/SKILL.md<br/>procedures"]
    hooks["hooks/*.sh<br/>Claude Code hooks"]
    inst["install/install.sh · install.ps1"]
  end
  profile["~/.agent-playbook/user-profile.md<br/>private preferences (optional)"]
  subgraph machine["Each machine's user profile"]
    rules["Generated instructions<br/>core + profile"]
    sk["Installed skills"]
    hk["~/.claude/hooks/agent-playbook/<br/>+ guard registered in settings"]
  end
  subgraph project["Each project repository"]
    instr["CLAUDE.md / AGENTS.md /<br/>.github/copilot-instructions.md"]
    mem["DESIGN.md · DecisionLog.md ·<br/>LearningLog.md · docs/Verify.md"]
    pset[".claude/settings.json<br/>Stop hook with the project's check"]
  end
  core --> inst
  skills --> inst
  hooks --> inst
  profile --> inst
  inst --> rules
  inst --> sk
  inst --> hk
  rules -.->|loaded every session| agent((Agent))
  sk -.->|loaded when a task matches| agent
  instr -.->|loaded in that project| agent
  mem -.->|read and updated as work goes| agent
  hk -.->|runs on every Bash command| agent
  pset -.->|runs before a turn ends| agent
```

### 1. Core rules (`instructions/core.md`)

The short, always-loaded baseline: numbered working rules, safe-command rules, secrets, project memory, communication, and a table of skills. Every session pays for its length in context, so it stays brief and points to skills for detail. The rules are generic (D-005, D-010). A user's preferences come from their private profile, which the installer appends to the generated file.

A project's own instructions file adds to the core rules and wins where they differ.

### 2. Skills (`skills/<name>/SKILL.md`)

Each skill is a folder with a `SKILL.md` in the Agent Skills format that Claude Code, VS Code Copilot and Visual Studio Copilot all read (D-004, L-002). The frontmatter `description` tells the agent when to use it. The body is loaded only when the agent starts the skill or the user types `/name`.

| Kind | Skills | Started by |
|---|---|---|
| Before a change | `investigate`, `blast-radius` | The agent, when a task matches |
| Making a change | `safe-change`, `script-modes`, `parallel-work` | The agent |
| After a change | `verify`, `self-review`, `log-entry` | The agent |
| Project setup | `project-docs` | The agent, only after the user asks or accepts the offer |
| Session control | `pause`, `refresh`, `personalize` | Only the user, by typing the name (`disable-model-invocation`, L-001) |

Skills use only the frontmatter fields all three tools honor (`name`, `description`, `argument-hint`, `disable-model-invocation`). `tools/check-skills.sh` enforces this and the YAML rules that broke once (L-004).

### 3. Project memory (in each repository)

The core rules ask every project to keep four files, created by `/project-docs` or a project template:

| File | Holds | Changes when |
|---|---|---|
| Instructions file | Project basics, how to run, check, test, deploy and roll back, project rules | The way of working changes |
| `DESIGN.md` | What exists now: hosting, accounts and where secrets live, backups, open items | The system changes |
| `DecisionLog.md` | Numbered `D-` entries: decision, reasoning, status | A choice is made; old entries are superseded, never edited to reverse them |
| `LearningLog.md` | Numbered `L-` entries: what happened, cause, next time | Something broke for a non-obvious reason |

Plus `docs/Verify.md`, the project's checklist for the `verify` skill.

At the start of each task the agent checks these exist (D-008, D-009). If any are missing and there's no `.agent/project-docs-opt-out.md`, it offers setup once. In a team repository the files can live in `.agent/`, hidden with `.git/info/exclude`, so teammates never see them.

These files are the hand-off between sessions, tools and people. An agent's own memory may be behind them, because several sessions can be working at once, so the rules tell it to re-read the files rather than trust what it remembers.

### 4. Hooks (`hooks/`, Claude Code only)

Hooks are scripts Claude Code runs at fixed points. Unlike rules, they don't depend on the agent remembering anything.

| Script | Event | Registered in | What it does |
|---|---|---|---|
| `guard-bash.sh` | `PreToolUse`, Bash tool | User settings, so every project | Answers **ask** for pushes, history rewrites, discarding uncommitted work, broad recursive deletes and commands on other machines. Answers **deny** for a commit whose changes hold a likely secret or a key or `.env` file. Otherwise stays silent and normal permissions apply (D-012) |
| `run-check.sh` | `Stop` | Each project's `.claude/settings.json`, with that project's command | Runs the project's fast check before the agent ends a turn. On failure it blocks the stop and hands the output back to the agent (D-013) |
| `check-syntax.sh` | (a command, not a hook) | Used as a project's check | Parses every tracked or new shell, Python, JavaScript, JSON, YAML and PowerShell file without running it |

A hook's **ask** reaches the user in every permission mode, including modes where an automatic classifier would otherwise decide. That is why the guard exists, rather than relying on the rules or on permission `ask` rules, which match command prefixes and miss forms like `cd x && git push` (D-012).

The project's check command lives in that project's committed settings, not in Markdown the hook reads at run time. A cloned repository's text therefore can't make the hook run arbitrary commands, and project settings fall under Claude Code's workspace trust (D-013).

The guard is a safety net against mistakes, not a security boundary. It matches patterns in command text, and a determined command can get around it.

## What happens in a session

```mermaid
sequenceDiagram
  actor U as User
  participant A as Agent
  participant G as guard-bash.sh
  participant C as run-check.sh
  participant R as Repository
  Note over A: Loads core rules, profile,<br/>project instructions
  U->>A: Task
  A->>R: Start-of-task check: project memory present?
  A->>R: Read DESIGN.md, logs (investigate)
  A->>A: Picks skills that match (safe-change, script-modes…)
  loop Each shell command
    A->>G: Bash command
    G-->>A: silent / ask user / deny with reason
  end
  A->>R: Edits, commits (self-review first)
  A->>C: Turn ends
  C->>R: Uncommitted non-Markdown changes? Changed since last pass?
  alt check fails
    C-->>A: block, with last 60 lines of output
    A->>R: Fixes, then tries to stop again
  else passes or nothing to check
    C-->>A: stop allowed
  end
  A->>U: Summary: changed, verified, not verified, decisions
```

### The fast check loop in detail

`run-check.sh` takes one argument, the check command, and runs it with `bash -c` at the root of the checkout the agent is in (a worktree, if it's in one).

- **No uncommitted changes, or only Markdown changes:** it does nothing.
- **Same changes as at the last pass:** it does nothing. It fingerprints the command, the diff and the untracked files, and stores passes and failures in `${XDG_STATE_HOME:-~/.local/state}/agent-playbook/checks/`.
- **Check fails:** it blocks the stop and gives the agent the last 60 lines of output.
- **Same failure again with nothing changed:** it lets the agent stop and shows the user a message, so a check the agent can't fix doesn't loop.
- **Environment:** Claude Code may have been started without the login shell's setup, from a service, IDE or shortcut. If nvm is installed, the hook loads its default Node, or the version in the project's `.nvmrc` (L-005). The check times out after `AGENT_CHECK_TIMEOUT` seconds (default 300).

### Parallel sessions

Two sessions in one checkout edit and commit each other's files. Core rule 10 and the `parallel-work` skill put each concurrent task in its own git worktree and branch (D-014):

```mermaid
flowchart LR
  mainco[("main checkout<br/>branch main")]
  w1["checkout under .claude/worktrees/a<br/>branch worktree-a"]
  w2["checkout under .claude/worktrees/b<br/>branch worktree-b"]
  mainco -->|"claude --worktree a"| w1
  mainco -->|"claude --worktree b"| w2
  w1 -->|"verified: merge --ff-only"| mainco
  w2 -->|"verified: merge"| mainco
  mainco -->|"deploy only from here"| live((Live system))
```

The installer sets `worktree.baseRef` to `head`, so a worktree starts from your local commits rather than the remote's, which may be behind because pushing always needs approval. It also adds `.claude/worktrees/` to the global git ignore file. Gitignored files a worktree needs, such as `.env`, are listed in the repository's `.worktreeinclude`.

## Installation model

The installers default to a dry run and change nothing without `--execute` or `-Mode Execute` (D-003). They copy files rather than linking them, so a backup of the profile folder holds real files (D-002).

| Target | Rules | Skills | Hooks |
|---|---|---|---|
| Claude Code (Linux, WSL, macOS), `install.sh` | `~/.claude/agent-playbook.md`, imported by one line in `~/.claude/CLAUDE.md` | `~/.claude/skills/` | `~/.claude/hooks/agent-playbook/`, guard in `~/.claude/settings.json` (needs `jq`) |
| Claude Code (Windows), `install.ps1 -Target claude` | Same paths under `%USERPROFILE%` | Same | Not yet: hooks are bash |
| Copilot CLI and VS Code | `~/.copilot/instructions/agent-playbook.instructions.md` | `~/.copilot/skills/` | None |
| Visual Studio 2026 | Marked block in `%USERPROFILE%\copilot-instructions.md` | `~/.copilot/skills/` | None |

How the installer stays safe to rerun:

- **It touches only what it made.** Skill folders carry a `.agent-playbook` marker, and only marked folders are replaced or removed. Hook entries in settings are found by the `/hooks/agent-playbook/` path in their command, so other hooks are left alone.
- **It backs up first.** Every existing file it edits is copied to `<file>.bak-<timestamp>` before the change.
- **Reruns are idempotent.** Unchanged settings aren't rewritten, and the import line and ignore entry are added only once.
- **Uninstall reverses it.** It removes skills, generated rules, the import line, hook files and hook entries. It keeps the user profile, `worktree.baseRef` and the ignore line.

## Trust and safety boundaries

| Concern | How it's handled |
|---|---|
| Personal details in a shared repository | `main` stays generic (D-010). Preferences go in a local profile, and machine facts in local or project files. Verify.md greps for addresses and names before every commit |
| Secrets | Rules forbid printing or committing them, and the guard refuses commits that look like they hold one. It reports file, line and kind, never the value |
| Hard-to-undo actions | Rules require asking, and the guard forces a prompt for the common git and remote cases |
| A check command from an untrusted clone | The command comes from project settings under workspace trust, not from Markdown at run time |
| A hook failing | The guard asks for everything if `jq` is missing rather than failing open. A crashing hook is a non-blocking error in Claude Code, so work continues |
| Tools without hooks (Copilot) | Rules and skills still apply. Enforcement is by instruction only |

## Extending it

- **A new skill:** add `skills/<name>/SKILL.md` and a row in the core rules' skill table and in DESIGN.md, run `bash tools/check-skills.sh`, then reinstall.
- **A new guarded pattern:** add it to `guard-bash.sh`, with `expect` cases in `tools/test-hooks.sh` for both the command that should prompt and a near miss that shouldn't. Run the tests.
- **A new file type for `check-syntax.sh`:** add the extension and its parser, plus a good and a broken case in the tests.
- **A rule change:** edit `instructions/core.md`, keep it short, and record why in DecisionLog.md. Superseding a decision means a new entry and a status change on the old one.
- **Personal variants:** keep them in a separate private repository or the local profile, never in `main` (D-011). Shared code stays identical so changes can be carried across.
