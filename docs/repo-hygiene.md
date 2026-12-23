# Repo hygiene note

`node_modules/` and `dist/` were committed to this repository in the past. A `.gitignore` now prevents new files from being added, but the already-tracked copies stay until removed from the index.

Run locally once:

```bash
git rm -r --cached node_modules dist
git commit -m "chore: stop tracking node_modules and dist"
git push
```

Files stay on your disk; only Git stops tracking them. `package-lock.json` stays tracked on purpose — it pins dependency versions.
