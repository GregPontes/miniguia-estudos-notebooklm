---
name: "/commit"
description: "Helper skill to automatically run git add and commit changes in this repository."
---

# Workflow: /commit

When the user types `/commit`, you should perform the following actions:

1. Run `git status` to identify modified and untracked files.
2. Ask the user for a short, descriptive commit message or suggest one based on the status.
3. Once the commit message is confirmed, run:
   ```bash
   git add .
   git commit -m "<commit message>"
   ```
4. Inform the user of the success of the commit.
