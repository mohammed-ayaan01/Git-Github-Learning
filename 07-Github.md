## 📝 Markdown Files
GitHub renders `.md` (Markdown) files automatically — used for README, documentation, and notes like this repo.

```markdown
# Heading 1
## Heading 2
**bold text**
*italic text*
`inline code`
```

```markdown
- Bullet point
1. Numbered point
> Blockquote
```

```markdown
​```bash
git status
​```
```
> A fenced code block (triple backticks) with a language tag (like `bash`) enables syntax highlighting.

> A `README.md` in the root of a repo is automatically displayed on the repo's GitHub homepage.

---

## 🔑 SSH Keys
SSH keys let you authenticate with GitHub without typing a username/password (or token) every time you push or pull.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
> Generates a new SSH key pair (public + private) on your machine.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
> Starts the SSH agent and adds your private key to it.

```bash
cat ~/.ssh/id_ed25519.pub
```
> Displays your public key — copy this and add it under GitHub → Settings → SSH and GPG keys.

Important distinction to keep in your notes:

> 🔒 Never share ~/.ssh/id_ed25519 (private key).

> ✅ ~/.ssh/id_ed25519.pub is the key you upload to GitHub.

```bash
ssh -T git@github.com
```
> Tests the connection — confirms GitHub recognizes your key.

> Once set up, remotes use the SSH URL format:
```
git@github.com:username/repo-name.git
```

---

## 🍴 Fork vs Clone
Both get a copy of a repository, but for different purposes.

| | Fork | Clone |
|---|---|---|
| What it does | Copies a repo to **your own GitHub account** | Copies a repo to **your local machine** |
| Where it lives | On GitHub (remote) | On your computer |
| Use case | Contributing to someone else's project | Working on a repo you already have access to |
| Connection to original | Linked — can open Pull Requests back to it | None — just a local working copy |

> **Typical open-source contribution flow:** Fork the repo on GitHub → Clone *your fork* locally → make changes → push to your fork → open a Pull Request to the original repo.

```bash
git clone <repo-link>
```
> Clones a repository (yours or a fork) to your local machine.

---

## 📐 Conventional Commits
A standardized format for writing commit messages, making history easier to read and enabling automated changelogs.

```
<type>: <short description>
```

Common types:
| Type | Meaning |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation changes only |
| `style` | Formatting changes (no logic change) |
| `refactor` | Code change that's neither a fix nor a feature |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks, config, dependencies |

```bash
git commit -m "feat: add login validation"
git commit -m "fix: resolve null pointer on submit"
git commit -m "docs: update README with setup instructions"
```

> Keeps commit history scannable — you can tell what changed at a glance without opening the diff.

---

## 🔄 Git Fetch and Git Pull
Both bring changes from a remote repository, but they behave differently.

```bash
git fetch
```
> Downloads new commits/branches from the remote **without merging them** into your current branch. Safe — lets you review changes first with `git log origin/main` or `git diff main origin/main` before merging.

```bash
git pull
```
> Equivalent to `git fetch` followed by `git merge` — downloads changes **and** immediately merges them into your current branch.

| | `git fetch` | `git pull` |
|---|---|---|
| Downloads changes | ✅ | ✅ |
| Merges automatically | ❌ | ✅ |
| Risk of surprise conflicts | Low (you review first) | Higher (merges right away) |

> **Rule of thumb:** use `git fetch` when you want to inspect incoming changes first; use `git pull` when you're confident and just want to sync quickly.

---