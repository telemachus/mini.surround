# Fork notes

This fork adds a brief highlight to the `sa`, `sd` and `sr` actions.
All fork work lives on the `highlight` branch.
The `main` branch holds upstream code only.

## What the fork changes

+ `lua/mini/surround.lua` adds `flash_*` helpers and calls them from `MiniSurround.add`, `MiniSurround.delete` and `MiniSurround.replace`.
+ The same file adds a `flash` entry to `H.ns_id`.
+ `H.create_default_hl` defines three extra groups: `MiniSurroundAdd`, `MiniSurroundDelete` and `MiniSurroundReplace`.
+ `doc/mini-surround-highlight.txt` documents those groups.
+ `README.md` is replaced with a short fork notice.
+ `stylua.toml` is added, set to upstream's code style.

To list the current changes, run `git diff upstream/main...highlight --stat`.

## Remotes

+ `upstream` is `nvim-mini/mini.surround` on GitHub.
+ `origin` fetches from the private mirror and pushes to both the mirror and GitHub.
+ `pluggo` installs the `highlight` branch from GitHub.

## Merging upstream

Merge upstream into `highlight`, and never rebase it.
A merge keeps the published history, so the push needs no force.

```console
git switch highlight
git fetch upstream
git log --oneline highlight..upstream/main
git merge --no-ff --no-commit upstream/main
```

`--no-commit` stops before the merge commit, so the checks below can run first.

The `log` line shows the incoming commits.
Read them before merging.
Upstream commits marked `(ALL)` touch every mini module.
They often change shared helpers, such as `H.highlight_range`, that the fork calls.

## Resolving conflicts

+ `README.md` conflicts whenever upstream edits its README.
  Keep the fork's version with `git checkout --ours README.md`.
  Check whether the upstream change also belongs in the fork notice.
+ `lua/mini/surround.lua` conflicts most often in the fork's hunks.
  Those are the action functions, `H.ns_id` and `H.create_default_hl`.
  Keep both sides: upstream's new code and the fork's `flash_*` calls.
+ If upstream renames or changes a helper that `flash_show` uses, update `flash_show` to match.
  `H.highlight_range` is the main dependency.

## Commit message

List the upstream commits and note each conflict and how it was resolved.

```text
Bring in N upstream commits:

  abc1234 first upstream subject
  def5678 second upstream subject

README.md conflicted with abc1234.
Keep the fork's README.
```

## Checks before pushing

+ `saiw)`, `sd)` and `sr)]` work and flash.
+ Pressing `<Esc>` at an `sa` or `sr` prompt clears the flash.
+ `:checkhealth mini` shows no errors, if the check exists.
+ `:help mini-surround-highlight.txt` opens.

## Publishing

```console
git push origin highlight
git push origin upstream/main:main
```

The second push keeps the fork's `main` in step with upstream.
Then update the installed copy with `pluggo`.
