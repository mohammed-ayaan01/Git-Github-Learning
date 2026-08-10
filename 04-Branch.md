## 🧭 Structure
 
```
Main Branch                         UI Branch
    |                                   |
    |-- Basic Structure                 |
    |                                   |
    |-- Added Login   -- Branch --->    |-- Fixed .html
    |                                   |
    |-- Added Signup                    |-- Fixed .css
    |                                   |
    |<--------- Merge Commit -----------|-- Finalize UI
```
 
---
## 🌿 Branching & Merging
Branching lets you create a new branch off your main branch so you can work on features independently, without affecting the main project.
 
```bash
git branch <branch name>
```
> Creates a new branch (off your current branch) with a user-defined name.
 
```bash
git branch
```
> Lists all local branches and marks the current branch with *.
 
```bash
git switch <branch name>
```
> Switches to the branch you want to work on.
 
```bash
git switch -c <branch name>
```
> Creates a new branch with the given name and automatically switches to it.
 
```bash
git merge <branch name>
```
> Merges the specified branch into your current branch.
 
**Saving Changes**
> A merge sometimes opens an editor (like Vim) to write a commit message.
 
> Press `Escape` to enter normal mode, then type `:wq` to save changes and quit.
 
```bash
git branch -d <branch name>
```
> Deletes the branch — only works if the branch has already been merged. Use `-D` to force-delete an unmerged branch.
 
**Note**
> A branch is just a pointer to a commit.
 
---
## 💥 Merge Conflicts
Editing the same lines of a file differently on two branches causes a merge conflict when you try to merge them.
 
**Conflict**
```
Automatic merge failed: fix conflicts <file name>
```
 
**Identification**
> Git adds conflict markers directly inside the file to show where the conflicting changes are:
 
```
<<<<<<< HEAD
change2
=======
change1
>>>>>>> ui
```
> - `<<<<<<< HEAD` marks the start of your current branch's version (e.g. `master`)
> - `=======` separates the two conflicting versions
> - `>>>>>>> ui` marks the end, showing the incoming branch's version (e.g. `ui`)
 
**Resolve**
> Manually edit the file to keep the correct content, then remove all the conflict markers. Once resolved, stage and commit:
 
```bash
git add <file name>
git commit -m "Resolved merge conflict"
```
---

## ✅ Best Practices

> **One Feature → One Branch** — keep each branch focused on a single feature or fix.

> **Never develop directly on main** — always branch off before making changes.

> **Delete merged branches after completion** — keeps your branch list clean and avoids confusion later.

> **Use meaningful branch names** — e.g. `feature/login-page` instead of `branch1`.

> **Keep branches short-lived** — merge and delete quickly to avoid painful, large merge conflicts down the line.

---
