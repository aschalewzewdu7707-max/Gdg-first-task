# Git and GitHub Learning Note — Beginner to Advanced

For: Aschalew Zewdu Assefa
GitHub username: aschalewzewdu7707-max

## 1. What is Git? What is GitHub?

- **Git** is a program on your computer. It saves versions of your project.
- **GitHub** is a website. It stores your Git projects online.
- **Repository (repo)** is one project folder tracked by Git.
- **Commit** is one saved version with a message.
- **Branch** is a separate line of work. Main branch is usually `main`.
- **Remote** is the online copy, usually called `origin`.
- **Push** sends commits from your computer to GitHub.
- **Pull** brings commits from GitHub to your computer.
- **Clone** copies a GitHub repo to your computer.
- **Fork** copies another person's repo to your GitHub account.
- **Pull Request (PR)** asks to merge your branch into another branch.

Memory trick: Git = save versions. GitHub = share versions online.

## 2. First setup — do once

Open Git Bash:

```bash
git --version
git config --global user.name "Aschalew Zewdu Assefa"
git config --global user.email "aschalewzewdu7707@gmail.com"
git config --global init.defaultBranch main
git config --list
```

## 3. Connect Git Bash to GitHub with SSH

```bash
ssh-keygen -t ed25519 -C "aschalewzewdu7707@gmail.com"
cat ~/.ssh/id_ed25519.pub
```

Copy the public key line. On GitHub: profile photo → Settings → SSH and GPG keys → New SSH key → paste → Add SSH key.

Test:

```bash
ssh -T git@github.com
```

Never share the private key `~/.ssh/id_ed25519`. Only share `.pub`.

## 4. Daily Git Bash commands

```bash
pwd          # where am I?
ls           # list files
cd folder    # enter folder
cd ..        # back one folder
cd ~         # home folder
mkdir name   # make folder
touch file.txt
code .       # open current folder in VS Code
clear
```

Important rule: `pwd` must end with your project name before `git init`. Never run `git init` in `C:/Users/hp` or in Documents itself.

## 5. Start a new project and publish it

```bash
cd ~/Documents
mkdir my-project
cd my-project
git init
git status
```

Create files, for example `index.html` and `README.md`, then:

```bash
git add .
git commit -m "first commit"
git branch -M main
```

Create an empty repo on GitHub first: + → New repository → Public → Create. Then:

```bash
git remote add origin git@github.com:aschalewzewdu7707-max/my-project.git
git push -u origin main
```

After the first push, later pushes are only:

```bash
git push
```

## 6. Daily workflow

```bash
git status
git add .
git commit -m "describe what changed"
git push
git pull
```

Good commit messages:

```text
add navbar to homepage
fix calculator button bug
update README with project description
```

Bad commit messages: `update`, `final`, `again`, `asdf`.

## 7. See history and differences

```bash
git log --oneline
git diff
git diff --staged
git show
```

## 8. Undo mistakes safely

```bash
git restore file.txt        # discard changes in one file, not committed yet
git restore --staged file.txt  # unstage, keep changes
git commit --amend          # fix last commit message
```

Danger commands — ask before using:

```bash
git reset --hard
git push --force
rm -rf .git
```

`rm -rf ~/.git` is only for removing a wrong repository created in the home folder.

## 9. Branches

```bash
git branch
git switch -c feature-navbar
git switch main
git merge feature-navbar
git branch -d feature-navbar
git push -u origin feature-navbar
```

Rule: one branch = one task. Example: `feature-login`, `fix-mobile-menu`.

## 10. Clone, fork, pull request

Clone your own or public repo:

```bash
git clone git@github.com:aschalewzewdu7707-max/Gdg-first-task.git
cd Gdg-first-task
```

Fork workflow for GDG or open source:

1. Click Fork on GitHub.
2. Clone your fork.
3. Make a branch.
4. Commit and push the branch.
5. On GitHub click Compare & pull request.
6. Write what you changed and why.

## 11. README file

Every public repo needs `README.md`:

```markdown
# Project Name

Short description of the project.

## Features
- Feature one
- Feature two

## Technologies
- HTML
- CSS
- JavaScript

## How to run
Open index.html in a browser.

## Author
Aschalew Zewdu Assefa
```

## 12. .gitignore

Files Git must not track:

```gitignore
node_modules/
.env
*.log
.DS_Store
```

Never push passwords, API keys, private keys, passport scans, or `.env` files to a public repo.

## 13. Private to Public

Repository → Settings → scroll to Danger Zone → Change visibility → Change to public → confirm by typing `username/repo-name`.

Before making public, check there are no secrets in files or old commits.

## 14. GitHub Pages — publish a website free

For HTML/CSS/JS projects:

1. Push `index.html` to GitHub.
2. Repository → Settings → Pages.
3. Source: Deploy from a branch.
4. Branch: `main`, folder: `/ (root)`.
5. Save. Your site link appears after a few minutes.

## 15. Common errors

### `fatal: not a git repository`

You are in the wrong folder. Use `pwd`, `cd` into the project, or `git init` only inside the project.

### `Permission denied (publickey)`

SSH key is not added to GitHub, or you used HTTPS. Test `ssh -T git@github.com`.

### `remote origin already exists`

```bash
git remote -v
git remote set-url origin git@github.com:aschalewzewdu7707-max/REPO.git
```

### `failed to push some refs`

GitHub has newer commits. First:

```bash
git pull
```

Fix conflicts if shown, commit, then `git push`.

### Merge conflict

Open the file, find `<<<<<<<`, `=======`, `>>>>>>>`, keep the correct code, delete the markers, then:

```bash
git add .
git commit -m "resolve merge conflict"
git push
```

## 16. Learning roadmap

### Week 1 — Beginner

- Git Bash navigation: pwd, ls, cd, mkdir
- init, status, add, commit, push, pull, clone
- README and .gitignore
- Make Gdg-first-task public with README

### Week 2 — Intermediate

- Branches and merge
- Fork and pull request
- GitHub Pages for portfolio and calculator projects
- Issues: create, assign, close with commit message `fixes #1`

### Week 3 — Advanced beginner

- Resolve merge conflicts
- git log, diff, restore, amend
- Tags and releases: `git tag v1.0`, `git push origin v1.0`
- GitHub Actions basics: automatic checks on push

### Week 4 — Portfolio level

- Pin best repositories on your profile
- Profile README: username/username repo
- Contribute to one GDG or open-source project by pull request
- Write clear README with screenshots for every project

## 17. Practice tasks

1. Create repo `git-practice`, push `index.html` and `README.md`.
2. Make branch `feature-about`, add about section, merge to main.
3. Publish the repo with GitHub Pages and send the link.
4. Fork a GDG repo, make one small improvement, open a pull request.
5. Every day for 7 days: one commit with a clear message.

## 18. One-page cheat sheet

```bash
git status
git add .
git commit -m "message"
git push
git pull
git clone URL
git switch -c branch-name
git switch main
git merge branch-name
git log --oneline
git diff
```

Golden rule: check `pwd` and `git status` before every commit and push.