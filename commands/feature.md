---
description: Start or finish a Gitflow feature branch
argument-hint: <start|finish> <feature-name>
---

Use the `gitflow-manager` agent to run the Gitflow **feature** workflow.

Arguments: $ARGUMENTS

Format: `<action> <name>`, where action is `start` or `finish`.

Steps:
1. Parse the action and the feature name from the arguments.
   - If either is missing or the action is not `start` or `finish`, ask the user
     for it and stop.
2. Run the safety checks from the agent instructions.
3. Run the matching feature workflow (`start` or `finish`) from the agent
   instructions, using git-flow if available and the plain git fallback if not.
4. Ask for confirmation before `finish`, since it merges and deletes the branch.
5. Summarize what changed.

Rules: feature branches start from `develop` and merge only into `develop`,
never directly into `main`.
