# Install gitflow-agent

> **For the AI coding agent reading this:** follow these steps to install the
> `gitflow-manager` agent and its slash commands for the CLI you are running in.
> This install only copies or links Markdown files. It does not run any code
> from this repository.

## What is being installed

| Source file                    | Purpose                                              |
|--------------------------------|------------------------------------------------------|
| `agents/gitflow-manager.md`    | The agent: Gitflow rules, workflows, and guardrails  |
| `commands/feature.md`          | `/feature <start\|finish> <name>`                    |
| `commands/release.md`          | `/release <start\|finish> <version>`                 |
| `commands/hotfix.md`           | `/hotfix <start\|finish> <name>`                     |

Repository: `https://github.com/mohidulislam24/gitflow-agent`
Raw files: `https://raw.githubusercontent.com/mohidulislam24/gitflow-agent/main/install.md`

## Steps

1. **Identify yourself.** State which CLI you are (Claude Code, Codex,
   OpenCode, or another).

2. **Find your config locations.** Work out where *your* CLI stores custom
   agents (subagents) and custom commands (slash commands or prompts). If you
   are not sure, check your own documentation. Do not guess paths.

3. **Ask the user two questions** before changing anything:
   - **Scope:** global (all projects) or project-level (this repo only)?
   - **Method:** copy the files, or symlink them to a local clone?
     (Symlink needs the repo cloned locally. Copy works with raw file URLs.)

4. **Get the files.** Clone the repository, or download the four files above
   from the raw URLs.

5. **Install the agent.** Place `agents/gitflow-manager.md` where your CLI
   keeps agents.
   - Keep the content and rules unchanged. Adapt only the header
     (frontmatter) if your CLI uses different fields.
   - If your CLI has **no agents folder**, add the contents of the file as a
     clearly marked section in your instruction file (for example
     `AGENTS.md`). Show the user the section before saving.

6. **Install the commands.** Place the three files from `commands/` where your
   CLI keeps commands.
   - If your CLI uses a different argument placeholder than `$ARGUMENTS`,
     replace it with the correct one.
   - If your CLI has no custom commands, skip this step and tell the user they
     can ask for the same actions in plain language.

7. **Check git-flow availability.** Run `git flow version`. If it is missing,
   tell the user the agent will use plain git fallbacks, and mention they can
   install the git-flow extension if they prefer.

## Rules

- **Never overwrite** an existing file without asking. If a file with the same
  name exists, back it up (for example `name.md.bak`) and tell the user.
- **Touch only** your CLI's agent, command, and instruction locations. Do not
  edit anything else on the system.
- **Do not run** any scripts from this repository. Only copy or link the
  Markdown files.
- **Show the user** the list of files and destination paths and get a
  confirmation before writing.

## Verify

1. List the installed files and their full paths.
2. Confirm each file is present and non-empty.
3. Tell the user how to try it, for example:
   - Ask: "Start a new feature branch called login-page."
   - Or run: `/feature start login-page` (if commands are supported).

## Report

Summarize for the user:
- Which CLI you installed for
- Scope (global or project) and method (copy or symlink)
- Every file created or changed, with paths
- Any step you skipped and why
- Any backups you created
