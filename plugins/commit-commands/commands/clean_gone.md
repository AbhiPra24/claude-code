---
description: Cleans up all git branches marked as [gone] (branches that have been deleted on the remote but still exist locally), including removing associated worktrees.
---

## Your Task

You need to execute the following bash commands to clean up stale local branches that have been deleted from the remote repository.

## Commands to Execute

1. **First, list branches to identify any with [gone] status**
   Execute this command:
   ```bash
   git branch -v
   ```
   
   Note: Branches with a '+' prefix have associated worktrees and must have their worktrees removed before deletion.

2. **Next, identify worktrees that need to be removed for [gone] branches**
   Execute this command:
   ```bash
   git worktree list
   ```

3. **Finally, remove worktrees and delete [gone] branches (handles both regular and worktree branches)**
   Execute this command:
   ```bash
    # Process all [gone] branches, removing '+' or '*' prefix if present
    CURRENT_BRANCH=$(git branch --show-current 2>/dev/null || true)
    git branch -v | grep '\[gone\]' | sed -E 's/^[+* ]+[ ]*//' | awk '{print $1}' | while read -r branch; do
      echo "Processing branch: $branch"
      # Find and remove worktree if it exists
      worktree=$(git worktree list --porcelain | grep -B2 "^branch refs/heads/$branch$" | grep "^worktree " | sed 's/^worktree //' || true)
      if [ ! -z "$worktree" ] && [ "$worktree" != "$(git rev-parse --show-toplevel)" ]; then
        echo "  Removing worktree: $worktree"
        git worktree remove --force "$worktree"
      fi
      # Delete the branch if not currently checked out
      if [ "$branch" = "$CURRENT_BRANCH" ]; then
        echo "  Skipping active branch: $branch (switch branches before deleting)"
      else
        echo "  Deleting branch: $branch"
        git branch -D "$branch"
      fi
    done
   ```

## Expected Behavior

After executing these commands, you will:

- See a list of all local branches with their status
- Identify and remove any worktrees associated with [gone] branches
- Delete all branches marked as [gone]
- Provide feedback on which worktrees and branches were removed

If no branches are marked as [gone], report that no cleanup was needed.

