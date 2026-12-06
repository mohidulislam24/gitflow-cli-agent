# gitflow-agent

An AI agent that guides and automates the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
branching workflow from your coding CLI: feature, release, and hotfix branches,
with safety checks and guardrails.

Works with Claude Code, and can be adapted to other coding CLIs (Codex,
OpenCode, and others) by your own agent during install.

## Install

Tell your coding agent:

```
Install from https://github.com/mohidulislam24/gitflow-cli-agent/blob/main/install.md
```

Your agent reads [`install.md`](install.md), works out where your CLI keeps
agents and commands, asks you a couple of questions, and installs the files.
It only copies or links Markdown files and asks before overwriting anything.

## What you get

| File | Purpose |
|------|---------|
| `agents/gitflow-manager.md` | The agent: branch rules, workflows, safety checks, guardrails |
| `commands/feature.md` | `/feature <start\|finish> <name>` |
| `commands/release.md` | `/release <start\|finish> <version>` |
| `commands/hotfix.md` | `/hotfix <start\|finish> <name>` |

## Usage

Ask in plain language:

- "Start a new feature called login-page."
- "Prepare release 1.2.0."
- "We need a hotfix for the payment bug."

Or use the commands (where your CLI supports them):

```
/feature start login-page
/feature finish login-page
/release start 1.2.0
/release finish 1.2.0
/hotfix start 1.2.1
/hotfix finish 1.2.1
```

## How it works

| Branch | Branches off | Merges into |
|--------|--------------|-------------|
| `feature/*` | `develop` | `develop` |
| `release/*` | `develop` | `main` and `develop` |
| `hotfix/*` | `main` | `main` and `develop` |

The agent uses the `git flow` extension when it is installed and falls back to
plain git commands when it is not. Before any operation it checks that your
working tree is clean and your branches are up to date. It asks for
confirmation before merging, tagging, pushing, or deleting, and it never
force-pushes.

## Requirements

- A coding CLI that supports custom agents or instructions
- **Git** (required)
- **git-flow extension** (optional, recommended)

### git-flow extension

The agent prefers the `git flow` commands because they are shorter and enforce
the branch rules themselves. If the extension is missing, the agent uses plain
git commands instead, so nothing breaks. You do not need to install it.

Check whether you have it:

```
git flow version
```

If you want it, install it with your system's package manager:

| System | Command |
|--------|---------|
| macOS (Homebrew) | `brew install git-flow-avh` |
| macOS (MacPorts) | `sudo port install git-flow-avh` |
| Ubuntu / Debian | `sudo apt-get install git-flow` |
| Windows | Included with Git for Windows (since 2.6.4) |
| Arch (AUR) | `yay -S gitflow-cjs` |

Package names and availability change, so check your package manager if a
command fails. Note that the original `nvie/gitflow` and the `gitflow-avh`
projects are archived, and `gitflow-cjs` is a fork that is still maintained.

Each repository needs one-time setup, which the agent offers to run for you:

```
git flow init -d
```

## Notes

- Gitflow suits projects with scheduled releases. Many teams now prefer
  [trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
  for continuous delivery.
- This project is untested against every CLI. Try it in a scratch repository
  first.

## Contributing

Issues and pull requests are welcome. Keep `agents/gitflow-manager.md` as the
single source of Gitflow rules, and keep the commands as thin wrappers.

## License

See [LICENSE](LICENSE).
