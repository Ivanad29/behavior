# Git workflow — Ivi's guide

This guide walks through the everyday workflow from Ivi's point of view.
Ivi's personal branch is called `ivi-branch`. The shared, stable branch is `main`.

> **Golden rule:** Ivi never works directly on `main`. All work happens on
> `ivi-branch`, and `main` only changes by merging finished work into it.

---

## 0. First time only: get the repository

```bash
git clone <repository-url>
cd <repository-folder>
```

Check the remote it points to:

```bash
git remote -v
```

---

## 1. Create Ivi's branch

Always start from an up-to-date `main`:

```bash
git switch main
git pull                      # get the latest main from the remote
git switch -c ivi-branch      # create ivi-branch and switch to it
git push -u origin ivi-branch # publish it and set up tracking
```

After `-u`, a plain `git push` / `git pull` on `ivi-branch` works without extra arguments.

> If `ivi-branch` already exists on the remote (e.g. Ivi is on a new computer):
> ```bash
> git fetch
> git switch ivi-branch
> ```

---

## 2. Daily work on `ivi-branch`

```bash
git switch ivi-branch         # make sure Ivi is on her branch
git status                    # see what changed
git add <file>                # stage specific files (or: git add .)
git commit -m "Short description of the change"
git push                      # upload commits to origin/ivi-branch
```

Commit small, logical steps with clear messages. Pushing often doubles as a backup.

---

## 3. Pull changes others have made

### 3a. Update the local `main`

```bash
git switch main
git pull
```

### 3b. Bring the new `main` into `ivi-branch`

Do this regularly, so `ivi-branch` doesn't drift far from `main`:

```bash
git switch ivi-branch
git merge main
git push
```

### Resolving conflicts

If someone else changed the same lines, git stops and marks the conflicts in the file:

```
<<<<<<< HEAD
Ivi's version
=======
version from main
>>>>>>> main
```

Ivi edits the file to keep the right content, deletes the markers, and then runs:

```bash
git add <file>
git commit                    # completes the merge
git push
```

To give up and return to the state before the merge: `git merge --abort`

---

## 4. Merge Ivi's finished work into `main`

First make sure `ivi-branch` is up to date with `main` (step 3) and everything is pushed.

### Option A: Pull Request (recommended)

1. On GitHub/GitLab, open a **Pull Request** (Merge Request) from `ivi-branch` into `main`.
2. A teammate reviews it (optional but good practice).
3. Click **Merge**.

### Option B: merge locally

```bash
git switch main
git pull                      # make sure main is current
git merge ivi-branch          # bring Ivi's work into main
git push                      # publish the updated main
```

---

## 5. After the merge: keep going

```bash
git switch main
git pull                      # main now includes Ivi's work
git switch ivi-branch
git merge main                # sync ivi-branch with the new main
```

Ivi can keep using `ivi-branch` for the next piece of work.

*(Optional)* Once a branch is fully merged and no longer needed, delete it:

```bash
git branch -d ivi-branch               # delete local branch
git push origin --delete ivi-branch    # delete remote branch
```

---

## Quick reference

| Goal | Command |
|---|---|
| Which branch am I on? | `git branch` or `git status` |
| Switch to my branch | `git switch ivi-branch` |
| Save work | `git add . && git commit -m "msg"` |
| Upload my work | `git push` |
| Get latest main | `git switch main && git pull` |
| Bring main into my branch | `git switch ivi-branch && git merge main` |
| Merge my work into main | Pull Request, or `git switch main && git merge ivi-branch && git push` |
| See branches + tracking | `git branch -vv` |
| See history | `git log --oneline --graph --all` |
