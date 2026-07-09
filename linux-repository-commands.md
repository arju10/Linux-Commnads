# Linux Repository Commands — Reference Notes

Quick reference for Git repositories and package repositories (APT / YUM-DNF).

---

## 🔹 Git — Setup & Cloning

```bash
git init
```
Initializes a new, empty Git repository in the current folder.

```bash
git clone https://github.com/user/repo.git
```
Downloads (copies) an existing remote repository to your local machine, including full history.

```bash
git config --global user.name "John"
git config --global user.email "john@example.com"
```
Sets your identity so commits are attributed correctly.

---

## 🔹 Git — Tracking Changes

```bash
git status
```
Shows which files are changed, staged, or untracked.

```bash
git add file.txt
git add .
```
Stages changes so they're ready to be committed.

```bash
git commit -m "Fix bug"
```
Saves staged changes to history with a message.

```bash
git diff
```
Shows line-by-line differences before staging/committing.

```bash
git log --oneline
```
Displays commit history in a compact form.

---

## 🔹 Git — Remote Repositories

```bash
git remote -v
```
Lists the remote repositories connected to your local repo.

```bash
git push origin main
```
Uploads local commits to a remote repository (e.g., GitHub).

```bash
git pull origin main
```
Fetches and merges the latest changes from a remote.

```bash
git fetch origin
```
Downloads changes from a remote without merging — lets you review first.

---

## 🔹 Git — Branching & Merging

```bash
git branch feature-x
```
Creates a new branch.

```bash
git checkout feature-x
# or newer syntax:
git switch feature-x
```
Switches to another branch.

```bash
git merge feature-x
```
Merges a branch's changes into the current branch.

```bash
git rebase main
```
Reapplies your commits on top of another branch for a cleaner history.

---

## 🔹 Git — Undoing Changes

```bash
git revert <commit-hash>
```
Creates a new commit that undoes a previous commit (safe for shared history).

```bash
git reset --hard HEAD~1
```
Moves the branch pointer back, discarding recent commits/changes.

```bash
git stash
git stash pop
```
Temporarily saves uncommitted work, then restores it later.

---

## 🔹 Package Repositories — APT (Debian/Ubuntu)

```bash
sudo apt update
```
Refreshes the local list of available packages from configured repositories.

```bash
sudo apt upgrade
```
Installs newer versions of all upgradable packages.

```bash
sudo apt install <package-name>
```
Installs a package from configured repositories.

```bash
sudo apt remove <package-name>
```
Uninstalls a package.

```bash
sudo add-apt-repository ppa:example/ppa
```
Adds a new software repository (PPA) to the system's sources list.

```bash
apt-cache search nginx
```
Searches available packages by name or description.

---

## 🔹 Package Repositories — YUM / DNF (RHEL/Fedora)

```bash
sudo dnf update
```
Updates all installed packages to their latest versions.

```bash
sudo dnf install <package-name>
```
Installs a package from configured repositories.

```bash
sudo yum-config-manager --add-repo <repo-url>
```
Adds or manages a repository configuration.

```bash
dnf repolist
```
Lists all currently enabled repositories.

---

### 📝 Notes
- Replace `<package-name>`, `<commit-hash>`, `<repo-url>` with your actual values.
- `git push`/`pull` assume `origin` is your remote name and `main` is your branch — adjust as needed.
