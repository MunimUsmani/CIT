# 🐙 Git and GitHub for Beginners

A short guide to the ideas behind Git and GitHub: commits, the staging area, branches, `HEAD`, merging, pull requests, and how real teams move code from a laptop to **staging** to **production**.

> **Analogy: a video game with save points.** Every **commit** is a save point. A **branch** is a parallel save slot where you can try risky changes without touching your main game. A **pull request** is asking your team to review and approve before your slot is merged into the main game.

## Table of Contents

1. [Why Version Control?](#1-why-version-control)
2. [Git vs GitHub](#2-git-vs-github)
3. [Key Words at a Glance](#3-key-words-at-a-glance)
4. [The Three Areas of Git (and the Staging Area)](#4-the-three-areas-of-git-and-the-staging-area)
5. [Your First Repository](#5-your-first-repository)
6. [Branches and HEAD](#6-branches-and-head)
7. [Merging](#7-merging)
8. [Remotes: Push, Pull, Fetch, Clone](#8-remotes-push-pull-fetch-clone)
9. [Pull Requests](#9-pull-requests)
10. [How It Works in the Real World](#10-how-it-works-in-the-real-world)
11. [Environments: Development, Staging, Production](#11-environments-development-staging-production)
12. [What Never to Commit](#12-what-never-to-commit)
13. [Undoing Things Safely](#13-undoing-things-safely)
14. [Command Cheat Sheet](#14-command-cheat-sheet)
15. [Practice Lab](#15-practice-lab)
16. [Common Beginner Mistakes](#16-common-beginner-mistakes)

---

# 1. Why Version Control?

Without version control, projects end up like this:

```text
project_final.py
project_final_v2.py
project_final_v2_REAL.py
project_final_v2_REAL_fixed_ali.py
```

**Version control** records every change to your code, so you can:

| Benefit | Meaning |
|---|---|
| **Go back in time** | Undo a mistake or see what the code looked like last week |
| **Work in parallel** | Many people (or many features) change the code at the same time |
| **See who changed what and why** | Every change has an author, a date and a message |
| **Experiment safely** | Try an idea on a branch and throw it away if it fails |
| **Back up your work** | Your code lives on GitHub as well as your laptop |

---

# 2. Git vs GitHub

They are **not** the same thing.

| | **Git** | **GitHub** |
|---|---|---|
| What is it? | A **tool** installed on your computer | A **website** that hosts Git projects |
| Does what? | Tracks changes, makes commits and branches | Stores repositories online, adds pull requests, reviews, issues, automation |
| Needs internet? | No | Yes |
| Alternatives | None really (it is the standard) | GitLab, Bitbucket |

> **Analogy:** Git is like Microsoft Word's "track changes" engine. GitHub is like Google Drive: a place online where you share it and collaborate.

---

# 3. Key Words at a Glance

| Word | Meaning |
|---|---|
| **Repository (repo)** | A project folder that Git is tracking, including its full history |
| **Commit** | A saved snapshot of your project, with a message and an ID like `3220519` |
| **Working directory** | The files you see and edit on your computer |
| **Staging area (index)** | A waiting room where you choose **which changes go into the next commit** |
| **Branch** | A separate line of work. Technically, a movable label that points to a commit |
| **`main`** | The default main branch. The official, stable version of the project |
| **`HEAD`** | A pointer to **where you are now**: the branch (and commit) you have checked out |
| **Remote** | A copy of the repo somewhere else, usually on GitHub |
| **`origin`** | The default name for your main remote |
| **Clone** | Download a full copy of a remote repo to your computer |
| **Fork** | Your own copy of someone else's GitHub repo (used for open-source projects) |
| **Merge** | Combine the work from one branch into another |
| **Merge conflict** | Two branches changed the same lines and Git cannot decide which to keep |
| **Pull request (PR)** | A request on GitHub to merge your branch, with a space for review and discussion |

---

# 4. The Three Areas of Git (and the Staging Area)

Your changes move through three areas:

```text
 Working directory      Staging area            Repository (history)
 (files you edit)       (next commit)           (saved commits)

     edit files  ──►  git add  ──►  git commit  ──►  saved snapshot
```

| Command | What it does |
|---|---|
| `git add file.py` | Moves the change into the **staging area** |
| `git commit -m "message"` | Saves everything in the staging area as a **commit** |

**Why a staging area?** It lets you build a clean commit. If you fixed a bug **and** started a new feature, you can stage and commit them **separately**.

> **Do not mix up two meanings of "staging":**
>
> - The **staging area** is a Git concept on your laptop (`git add`).
> - A **staging environment** is a test server that looks like the real one (see [section 11](#11-environments-development-staging-production)).

---

# 5. Your First Repository

### One-time setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Create a repo and make your first commit

```bash
mkdir my_project
cd my_project
git init
```

Create a file, then ask Git what it sees:

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	app.py

nothing added to commit but untracked files present (use "git add" to track)
```

Stage it, and check again:

```bash
git add app.py
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   app.py
```

Commit it:

```bash
git commit -m "Add app.py with a greeting"
git log --oneline
```

```text
3220519 Add app.py with a greeting
```

### Writing good commit messages

| Do | Don't |
|---|---|
| `Add login validation` | `stuff` |
| `Fix crash when the list is empty` | `fixed it` |
| Start with a verb, keep it short, say **what** and **why** | `asdfgh` |
| One logical change per commit | A giant commit of 20 unrelated changes |

`git status` is your best friend. Run it often.

---

# 6. Branches and HEAD

A **branch** is a separate line of work. Making a branch is instant and cheap, so Git users make them all the time.

```text
          main
            ↓
 A ── B ── C
```

Create a branch and switch to it in one go:

```bash
git switch -c feature/goodbye
```

Make a commit on it, then look at the history:

```bash
git log --oneline --graph --decorate --all
```

```text
* f21ec96 (HEAD -> feature/goodbye) Add goodbye message
* 3220519 (main) Add app.py with a greeting
```

### What is HEAD?

`HEAD` is a **"you are here" marker**. In the output above, `HEAD -> feature/goodbye` means you are currently on the `feature/goodbye` branch, and any new commit goes there.

```text
 main                  feature/goodbye
   ↓                         ↓
   C ───────────────────────D
                             ↑
                           HEAD
```

| Thing | What it points to |
|---|---|
| A **branch** (like `main`) | The **latest commit** on that line of work (the "branch head" or "tip") |
| **`HEAD`** | The branch (or commit) you are on **right now** |

Switch between branches with:

```bash
git switch main
git switch feature/goodbye
git branch
```

> **Detached HEAD:** if you check out an old commit directly, `HEAD` points at a commit instead of a branch. Commits you make there can get lost. If you see this warning, just `git switch main` to get back.

### Branch naming

| Prefix | Use | Example |
|---|---|---|
| `feature/` | A new feature | `feature/login-page` |
| `bugfix/` | A normal bug fix | `bugfix/empty-list-crash` |
| `hotfix/` | An urgent fix for production | `hotfix/payment-error` |

---

# 7. Merging

**Merging** brings the work from one branch into another. You switch to the branch that should **receive** the changes, then merge the other one in.

```bash
git switch main
git merge feature/goodbye
```

### Type 1: Fast-forward

If `main` has **not** changed since you branched, Git just slides the `main` label forward.

```text
Before:    A ── B              (main)
                 \
                  C            (feature)

After:     A ── B ── C         (main and feature)
```

```text
Updating 3220519..f21ec96
Fast-forward
 app.py | 1 +
 1 file changed, 1 insertion(+)
```

### Type 2: Merge commit

If **both** branches have new commits, Git creates a **merge commit** that joins them.

```text
*   0d13600 (HEAD -> main) Merge branch 'feature/a'
|\
| * 4250c12 (feature/a) Add a.py
* | d0595fc Add b.py
|/
* f21ec96 Add goodbye message
```

### Merge conflicts

A **conflict** happens when both branches changed the **same lines**. Git stops and asks **you** to decide.

```text
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Automatic merge failed; fix conflicts and then commit the result.
```

Git marks the file like this:

```text
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from X")
>>>>>>> feature/x
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` to `=======` | **Your** version (the branch you are on) |
| `=======` to `>>>>>>> feature/x` | The **incoming** version from the other branch |

**How to resolve a conflict:**

1. Open the file and **edit it** into the final version you want. Delete all three marker lines.
2. `git add app.py` to mark it resolved.
3. `git commit` to finish the merge.

Changed your mind? `git merge --abort` puts everything back as it was. Conflicts are **normal**. They are not a sign you did something wrong.

---

# 8. Remotes: Push, Pull, Fetch, Clone

A **remote** is a copy of your repo on a server like GitHub. Its default name is **`origin`**.

```text
   Your laptop                     GitHub (origin)
  ┌───────────┐   git push  ──►  ┌───────────┐
  │ local repo│                  │ remote repo│
  └───────────┘  ◄──  git pull   └───────────┘
```

| Command | What it does |
|---|---|
| `git clone <url>` | Download a full copy of a repo (history and all) |
| `git remote add origin <url>` | Connect your local repo to a GitHub repo |
| `git push -u origin main` | Upload your commits (`-u` remembers the link for next time) |
| `git push` | Upload new commits |
| `git fetch` | **Download** new commits from GitHub but **do not change** your files |
| `git pull` | `fetch` **+** merge. Download and update your current branch |

### Publishing a project for the first time

1. On GitHub, click **New repository** and create an empty repo.
2. Then, in your project folder:

```bash
git remote add origin https://github.com/your-username/my_project.git
git push -u origin main
```

> **Signing in:** GitHub no longer accepts your account password for Git commands. Sign in through the browser prompt (Git Credential Manager comes with Git for Windows), use the **GitHub CLI** (`gh auth login`), or set up **SSH keys**.

---

# 9. Pull Requests

A **pull request (PR)** is a GitHub page that says: *"I made changes on this branch. Please review them and merge them into `main`."*

### Why use PRs?

| Reason | Meaning |
|---|---|
| **Code review** | A teammate reads your changes and suggests improvements |
| **Discussion** | Comments on specific lines |
| **Automatic checks** | Tests and linters run on your branch before it is merged |
| **A record** | Why the change was made, who approved it |
| **Protection** | Teams often block direct pushes to `main`, so everything goes through a PR |

### The life of a PR

```text
1. Create a branch          git switch -c feature/login
2. Commit your changes      git add . / git commit -m "..."
3. Push the branch          git push -u origin feature/login
4. Open a pull request      (click "Compare & pull request" on GitHub)
5. Reviewers comment        you push more commits to the same branch to fix things
6. Checks pass + approval   ✅
7. Merge the PR             the changes land in main
8. Delete the branch        and update your local main with git pull
```

### Ways to merge a PR on GitHub

| Option | What it does | Result in history |
|---|---|---|
| **Create a merge commit** | Keeps every commit and adds a merge commit | Full detail, a bit busy |
| **Squash and merge** | Squashes all the PR's commits into **one** | Clean, one commit per PR |
| **Rebase and merge** | Replays the commits on top of `main` | A straight line |

> **Tips for a good PR:** keep it small, write a clear title, explain **what** changed and **why**, and review your own PR before asking others.

---

# 10. How It Works in the Real World

Most teams use a simple workflow called **GitHub Flow**:

- `main` always holds working, **deployable** code.
- Every change is made on a **short-lived branch**.
- Every change goes through a **pull request**.

### A day in the life: fixing a bug

| Step | What happens | Command or place |
|---|---|---|
| 1 | Get the latest code | `git switch main` then `git pull` |
| 2 | Create a branch for the bug | `git switch -c bugfix/empty-list-crash` |
| 3 | Fix it and test it on your laptop | edit, run, test |
| 4 | Commit | `git add .` then `git commit -m "Fix crash on empty list"` |
| 5 | Push your branch | `git push -u origin bugfix/empty-list-crash` |
| 6 | Open a pull request | GitHub website |
| 7 | **Automated checks (CI)** run the tests | GitHub Actions |
| 8 | A teammate reviews and approves | GitHub website |
| 9 | Merge the PR into `main` | GitHub website |
| 10 | **Automatic deployment** to staging, then production | CI/CD pipeline |
| 11 | Clean up | `git switch main`, `git pull`, `git branch -d bugfix/empty-list-crash` |

> After a **squash and merge**, `git branch -d` may refuse with "not fully merged". That is expected. Check that the PR shows as merged on GitHub, then use `-D` to force the delete.

### Other branching styles

| Style | Idea | Used by |
|---|---|---|
| **GitHub Flow** | `main` + short feature branches + PRs | Most small and medium teams |
| **Git Flow** | Extra `develop` and `release` branches | Older projects with scheduled releases |
| **Trunk-based** | Very small changes merged into `main` many times a day | Big teams with strong automation |

### Protected branches

Teams turn on **branch protection** for `main`, so nobody can push to it directly. Changes need a **pull request**, at least one **approval**, and **passing checks**. This stops one mistake from reaching users.

---

# 11. Environments: Development, Staging, Production

Real software is not run in just one place. Code moves through **environments**, each one closer to real users.

```text
  Development          Staging              Production
  (your laptop)   ──►  (test server)   ──►  (live, real users)
   "does it run?"      "does it work         "everyone uses it"
                        like the real thing?"
```

| Environment | Who uses it | Purpose | Data |
|---|---|---|---|
| **Development (dev)** | Developers | Build and try things | Fake or sample data |
| **Staging** | Testers, the team | A **copy of production** for final testing before release | Test data, similar to real |
| **Production (prod)** | Real users | The live product | **Real** user data |

> **Analogy: a restaurant.** Development is the chef experimenting in a home kitchen. Staging is a **dress rehearsal** in the real restaurant with staff as guests. Production is opening night with paying customers.

**How Git connects to the environments:**

```text
feature branch ──PR──► main ──auto-deploy──► Staging ──approve──► Production
```

- **CI (Continuous Integration):** every push automatically builds and runs the tests.
- **CD (Continuous Delivery or Deployment):** passing code is automatically deployed to staging, and to production after approval (or automatically).
- **Hotfix:** an urgent production bug gets a `hotfix/` branch, a fast review, and is merged and deployed straight away.

---

# 12. What Never to Commit

A file called **`.gitignore`** lists things Git should **ignore**.

```text
# Virtual environment (recreate it with: python -m venv venv)
venv/

# Python cache
__pycache__/
*.pyc

# Secrets
.env
secrets.toml

# Editor and OS files
.vscode/
.DS_Store
```

| Never commit | Why |
|---|---|
| **Passwords, API keys, tokens** (`.env`) | Anyone who can see the repo can steal them |
| **`venv/`** | Huge, and anyone can recreate it from `requirements.txt` |
| **`__pycache__/`** | Auto-generated files |
| **Large data files** | They make the repo slow |

> **If you commit a secret by accident:** deleting it in a later commit is **not enough**, because it stays in the history. **Change (rotate) the password or key immediately.**

---

# 13. Undoing Things Safely

| Situation | Command | Safe? |
|---|---|---|
| Discard changes to a file (before staging) | `git restore app.py` | ⚠️ Your edits are gone |
| Unstage a file (undo `git add`) | `git restore --staged app.py` | ✅ |
| Undo a commit that is **already shared** | `git revert <commit-id>` | ✅ Adds a new commit that cancels the old one |
| Fix the last commit message (not pushed yet) | `git commit --amend -m "New message"` | ✅ |
| Throw away **everything** since the last commit | `git reset --hard` | ❌ Destroys work |
| Overwrite the remote history | `git push --force` | ❌ Can wipe out teammates' work |

> **Rule:** never rewrite history that other people already have. Use `git revert`.

---

# 14. Command Cheat Sheet

| Task | Command |
|---|---|
| Set your name | `git config --global user.name "Name"` |
| Start a repo | `git init` |
| Copy a repo | `git clone <url>` |
| See the state | `git status` |
| Stage a file | `git add file.py` |
| Stage everything | `git add .` |
| Commit | `git commit -m "message"` |
| View history | `git log --oneline --graph --decorate --all` |
| See what changed | `git diff` |
| List branches | `git branch` |
| Create and switch | `git switch -c branch-name` |
| Switch branch | `git switch branch-name` |
| Merge a branch into the current one | `git merge branch-name` |
| Delete a merged branch | `git branch -d branch-name` |
| Connect to GitHub | `git remote add origin <url>` |
| Push | `git push -u origin branch-name` |
| Download without merging | `git fetch` |
| Download and merge | `git pull` |
| Cancel a merge | `git merge --abort` |

---

# 15. Practice Lab

Try the whole workflow with the quiz project, or any small project.

1. **Create** a folder with a `README.md`, run `git init`, and make your first commit.
2. **Create a repo** on GitHub and connect it with `git remote add origin ...`, then `git push -u origin main`.
3. **Make a branch** called `feature/add-note` and edit `README.md`. Commit.
4. **Look at the history** with `git log --oneline --graph --decorate --all`. Find `HEAD`.
5. **Push the branch** with `git push -u origin feature/add-note` and **open a pull request** on GitHub.
6. **Review your own PR**, then use **Squash and merge**.
7. Back on your laptop: `git switch main`, `git pull`, then delete the branch with `git branch -d feature/add-note`.
   *(After a **squash** merge, Git may say the branch is "not fully merged", because the squashed commit is a new one. If you are sure the PR was merged, use `git branch -D feature/add-note`.)*
8. **Create a conflict on purpose:** change the same line on two branches, merge them, and resolve it.

---

# 16. Common Beginner Mistakes

| Mistake | Fix |
|---|---|
| Committing straight to `main` on a team project | Always make a branch and open a PR |
| Forgetting `git add` before `git commit` | Run `git status` first to see what is staged |
| Huge commits with a vague message like `update` | Commit small, with clear messages |
| Committing `venv/` or `.env` | Add them to `.gitignore` **before** the first commit |
| Panicking at a merge conflict | Read the markers, edit the file, `git add`, `git commit` |
| Working for days without pulling | `git pull` often so conflicts stay small |
| Using `git push --force` | Almost never. Use `git revert` instead |
| Confusing Git and GitHub | Git is the tool, GitHub is the website |

**Golden rules**

1. **Commit small, commit often**, with a clear message.
2. **Branch for every change.** Keep `main` working.
3. **Pull before you start**, push when you are done.
4. **Never commit secrets.**
5. **`git status` is always safe.** Run it whenever you are unsure.
