## 🧭 Structure of Rebase
```
Main Branch                         UI Branch
    |                                   |
    |-- Basic Structure                 |
    |                                   |
    |-- Added Login   -- Branch --->    |-- Fixed .html
    |                                   |
    |-- Added Signup                    |-- Fixed .css
    |                                   |
    |<--------- Replay Commit ----------|-- Finalize UI
    |
    |-- Fixed .html
    |
    |-- Fixed .css
```

```
Before rebase:

A---B---C  main
     \
      D---E---F  ui


After:

A---B---C---D'---E'---F'  ui

D', E', and F' are new commits containing the same changes as D, E, and F, but they have new hashes.
```
> Unlike a merge (which creates a new "merge commit" joining two histories), rebase takes your branch's commits and **replays** them one by one on top of the target branch — resulting in a straight, linear history instead of a branching one.

---

## 🔁 Rebase
Instead of merging the two branch histories, rebase replays the commits unique to the current branch on top of another branch.

```bash
git rebase <branch name>
```
> Moves your current branch's commits to sit on top of the specified branch, avoiding a merge commit and creating new commits instead.

**Drawbacks**
> Rebase rewrites history — the original commits are replaced with new ones (different commit hashes), even though the changes look the same.

> Merge commits preserve the actual history of when branches diverged and joined; rebase erases that context in favor of a cleaner, linear log.

**⚠️ The Golden Rule of Rebasing**
> Never rebase a branch that others are already working on or have pulled — since rebase rewrites commit history, it can cause serious conflicts for anyone else using that branch. Only rebase your own local, unshared commits.

**Trick**

> Merge = combine histories
> Rebase = rewrite your commits onto a new base