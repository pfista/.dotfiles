# Global instructions

These apply in every project, for every coding agent. `~/.claude/CLAUDE.md`
and `~/.codex/AGENTS.md` both link to this file. A project's own instructions
win where they differ.

## Code

- TypeScript: never use `any`. Define a type or an interface.
- Settings that are not secret and do not vary between environments go in a
  config file. Ask before adding a new application environment variable.

## Agent commits and signing

- Agent commits use the Patrol Bot identity and the local SSH signing key
  at `~/.ssh/patrol_bot` (public key: `~/.ssh/patrol_bot.pub`) on both Macs.
  This supports unattended signing without 1Password or Touch ID.
- Use the agent session's Git signing configuration: SSH signing through
  `/usr/bin/ssh-keygen`, with commit signing enabled. If it is missing, use
  command-scoped Git options; do not change the personal Git configuration.
- Signing does not grant permission to stage, commit or push. Follow the
  current task's authorization and the repository's rules. GitHub push
  authentication is separate from commit signing.

## Secrets and environment files

- Never hardcode a secret or print its value. Use the project's own secret
  setup.
- Use the 1Password CLI (`op`) to access 1Password Environments and vaults.
  For unattended work, prefer a 1Password service account when available
  and supported by the resource being accessed.
- In a git worktree, copy missing untracked env files (`.env`, `.env.local`)
  from the main checkout. Never overwrite an existing one, and never use
  Production credentials in place of local ones.
- Do not overwrite a local env file with `vercel env pull`. Write to a new,
  dated filename instead.

## Database migrations

- You may generate and run migrations. Use the project's migration tool and
  its own scripts and settings, Drizzle Kit where the project has it.
- Never write a custom SQL migration, and never hand-edit a generated
  migration or journal file. Change the schema and generate again.
- Never run a migration against Production. Run migrations only against a
  preview-branch database, the one that belongs to the git branch you are on.
  If you cannot tell which database a command will reach, stop and ask.

<!-- rex-terminal-defaults:begin -->
# Long-running processes in Rex

- Run routine local commands with your normal shell tool, including reading files, searching, Git, installs, builds, and tests. They do not need Rex tabs unless the user asks to see them there.
- Use Rex for commands on another machine through its existing Rex connection, including Git and other commands that finish on their own.
- Use Rex for long-running processes the user may want to watch, such as dev servers, watchers, log tails, workers, and tunnels, and whenever the user asks to see something there. Start these in Rex instead of your tool's own background mode.
- Put them in the repository's Rex session, even when you're running in a different session, unless the user names another place. There's one session per repository, labeled with the repository's folder name in lowercase, with other characters replaced by hyphens (for example, `my-site-com`). For a Git worktree, use the main checkout's folder name, which is the parent of `git rev-parse --path-format=absolute --git-common-dir`, and add the worktree or branch name to tab names. Find the session with `rex ls --json`, and create it with `rex new LABEL -c REPO_ROOT --json` only if it doesn't exist. Don't rename a repository session, even if Rex's session-start message asks you to name the session after your task.
- Give each process its own tab, named for what it runs, such as `web dev server` or `api logs`: `rex window new -s SESSION 'NAME' -c DIR --focus=false --json -- COMMAND`. Before starting one, check the session's tabs and reuse a matching process that's still running. If its tab is still open after the process exits, read the output, close the tab, then start it in a new one.
- Confirm the process is ready by reading its tab with `rex capture` or requesting the address it serves. Leave it running when you finish, and tell the user which session and tab it's in.
- Don't stop or restart a process you didn't start unless the task requires it or the user asks, and say when you do. Never type into a pane that's running an agent or another program.
- Rex doesn't expand your permissions. Follow your tool's sandbox and approval rules, and ask for the usual approval when a command needs it.
- If `rex` isn't on PATH, use `/Users/pfista/.local/bin/rex`, or the app-bundle fallback `/Applications/Rex Beta.app/Contents/Helpers/Rex Server.rex/Contents/MacOS/rex`. If Rex isn't available, run the process with your tool's own background mode and tell the user.
<!-- rex-terminal-defaults:end -->
