# GIT Workflow practice 
I have created this repository for practising Git and Github for the task assigned to me

## What I practised

| `git init -b main` | Created a local Git repository with `main` as the starting branch. |
| `git status` | Checked whether my files were untracked, staged, or in conflict. |
| `git add` and `git commit` | Selected the changes for my next commit and saved them in the local history. |
| `git switch -c` and `git switch` | Created a feature branch and switched between it and `main`. |
| `git remote add origin` and `git push -u` | Connected my local repository to GitHub and uploaded both branches. |
| `git fetch origin` and `git merge origin/main` | Got the latest `main` from GitHub and tried to merge it into my feature branch. |
| `git log --oneline --graph --all` | Checked where the two branches split and where they came together. |

The working directory is where I edited my files. The staging area held the version I selected with `git add`, and `git commit` saved that screenshot to the local repository. In gitHub i shared the branches and reviewd the changes further

## How to reproduce the conflict

1. Initialize a repo on `main` with `git init -b main`. Commit a README, then create and commit `release-checklist.txt` with the line `Ready to merge.`

2. Run `git switch -c feature/validation-checklist`. Change the checklist line to `Validate changes before merging.` Stage and commit the change.

3. Run `git switch main`. Change the same line to `Review changes before merging.` Stage and commit this change as well.

4. Connect the local repo to an empty GitHub repository and push both branches. Open a pull request with `main` as the base and `feature/validation-checklist` as the compare branch.

5. In Git Bash, switch back to the feature branch, run `git fetch origin`, and then run `git merge origin/main`. Use `git status` to see the conflicting file.

6. Replace the whole conflict block in `release-checklist.txt` with `Review and validate changes before merging.` Run `git add release-checklist.txt`, commit the resolution, and push the feature branch. This updates the same pull request.

I got the conflict because both branches changed the same line from the same starting commit. I kept both requirements in the final line so that the checklist still asks for review and validation.

## Pull request and final check

On GitHub, check the README and checklist under **Files changed**. Then return to **Conversation** and use **Create a merge commit** to merge the pull request into `main`.

After the PR is merged, update the local copy and check the final line:

```bash
git switch main
git pull --ff-only
cat release-checklist.txt
```

To verify the published repo from a fresh copy, run these commands from the parent folder:

```bash
git clone https://github.com/chiragcoder11-art/git-workflow-practice.git git-workflow-verify
cat git-workflow-verify/release-checklist.txt
```

The checklist should say `Review and validate changes before merging.` in both copies.

## Links

- [My pull request](https://github.com/chiragcoder11-art/git-workflow-practice/pull/1)
- [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [GitHub Docs — Pull request quickstart](https://docs.github.com/en/pull-requests/get-started/pull-request-quickstart)