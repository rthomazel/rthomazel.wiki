## create branch pr-151 from pr 151.

Author is a contributor and you don't have write access to their branch, but you own the repo

```bash
git fetch origin pull/151/head:pr-151
```

## push all commits but the last N to remote

```bash
git push -q origin HEAD~1:<remote branch name>
```

## creates a branch pr-151 from PR#151 in an open source repo

```bash
git fetch origin pull/151/head:pr-151
```

## github gif in markdown

```md
![](name-of-giphy.gif)
```

## kill branches with no remotes

```bash
git branch -vv | grep ': gone]'|  grep -v "\*" | awk '{ print $1; }' | xargs -r git branch -D
```

## grep git source code

```bash
git grep <regexp> $(git rev-list --all)
```

## grep git commit messages

```bash
git log --grep="foo"
```

## push a few commits to origin

```bash
git push origin 91143c3:fix-52-2
```

where 91143c3 is the last commit you want to push, and fix-52-2 is the branch on origin to push to.
this actually pushes all child commits of 91143c3 to origin because commits are chained together.
so, if you'd like to push a range, push the head commit with this technique.

---

# git worktree/ jujutsu workspaces
```
while setting up the git worktree i ran into the following issues:
files like .env that are not versioned by git were not copied over.
mocks also not versioned and not copied over.
also jj seems to have a different approach to worktree's; they don't seem to be fully compatible. 
I ended up with different changes in git and jj. 
my code editor could only see git changes, this created a conflict on the visualizing the diffs. 
i tried creating a symbolic link to the main repositories git folder, that might have been the cause of the diff conflict. 
i settled for using git worktree directly and not jj as they seem to conflict in my code editor doesn't really view jj diffs.

potential next steps.

look into a way to visualize diff that is compatible with jj. 
```
