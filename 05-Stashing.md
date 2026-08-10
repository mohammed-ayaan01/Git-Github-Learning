## 📥 Stashing
Temporarily store changes without committing them.

**Problem Statement**
> Suppose you've modified several files, but need to switch context and commit something urgent on your main branch. What do you do without losing your current progress?

**Solution**
> Stash the changes temporarily to get a clean working tree, make your urgent commit, then retrieve your stashed changes afterward.

```bash
git stash
```
> Saves your uncommitted changes (staged and unstaged) and reverts the working directory to match the last commit.

```bash
git stash list
```
> Lists all stashed changes, most recent first.

```bash
git stash pop
```
> Applies the most recent stash back to your working directory and removes it from the stash list.


**Stash Conflict**
> Applying a stash can create a conflict similar to a merge conflict, shown using the same `<<<<<<<` / `=======` / `>>>>>>>` markers — resolve it the same way.

---