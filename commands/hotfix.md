---
description: Start or finish a Gitflow hotfix branch
argument-hint: <start|finish> <name-or-version>
---

Use the `gitflow-manager` agent to run the Gitflow **hotfix** workflow.

Arguments: $ARGUMENTS

Format: `<action> <name>`, where action is `start` or `finish` and name is the
hotfix name or version (for example `1.2.1`).

Steps:
1. Parse the action and the name from the arguments.
   - If either is missing or the action is not `start` or `finish`, ask the user
     for it and stop.
2. Run the safety checks from the agent instructions.
3. Run the matching hotfix workflow (`start` or `finish`) from the agent
   instructions, using git-flow if available and the plain git fallback if not.
4. For `finish`, check whether a `release/*` branch is active. If so, tell the
   user the hotfix should also go into that branch and use the manual steps.
5. Ask for confirmation before `finish`, since it merges into `main` and
   `develop`, creates a tag, and pushes.
6. Summarize what changed, including the tag created.

Rules: hotfix branches start from `main` and are the only branches that fork
directly from it. Finishing must merge into both `main` and `develop` (or the
active release branch) and tag `main`.
