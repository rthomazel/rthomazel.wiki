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
