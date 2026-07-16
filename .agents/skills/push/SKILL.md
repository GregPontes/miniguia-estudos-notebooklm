---
name: "/push"
description: "Helper skill to push commits to the remote repository on GitHub."
---

# Workflow: /push

When the user types `/push`, you should perform the following actions:

1. Run `git push -u origin main` or the current branch to push local commits to GitHub.
2. If there are permission issues, check if a token or authentication credentials need to be supplied.
3. Inform the user of the status of the push.
