---
description: Start or finish a Gitflow release branch
argument-hint: <start|finish> <version>
---

Use the `gitflow-manager` agent to run the Gitflow **release** workflow.

Arguments: $ARGUMENTS

Format: `<action> <version>`, where action is `start` or `finish` and version
is the release number (for example `1.2.0`).

Steps:
1. Parse the action and the version from the arguments.
   - If either is missing or the action is not `start` or `finish`, ask the user
     for it and stop.
2. Run the safety checks from the agent instructions.
3. Run the matching release workflow (`start` or `finish`) from the agent
   instructions, using git-flow if available and the plain git fallback if not.
4. Ask for confirmation before `finish`, since it merges into `main` and
   `develop`, creates a tag, and pushes.
5. Summarize what changed, including the tag created.

Rules: release branches start from `develop`. Only bug fixes, documentation,
and release tasks belong on them. No new features. Finishing must merge into
both `main` and `develop` and tag `main`.
