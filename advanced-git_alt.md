## push all commits but the last N to remote

```bash
git push -q origin HEAD~1:<remote branch name>
```

## creates a branch pr-151 from PR#151 in an open source repo

```bash
git fetch origin pull/151/head:pr-151
```