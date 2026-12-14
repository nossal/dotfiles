# git

Git and lazygit configuration, linked into place by the `dot` installer (see
`links.toml` in the repository root).

## Preview

![git st and git lg output](../._res/git.png)

## Files
| File | Linked to | Module | Purpose |
|---|---|---|---|
| `config` | `~/.config/git/config` | `base` | Main git configuration |
| `server.config` | `~/.config/git/profile` | `server` | Server overrides: no GPG signing, `vi` as editor |
| `config.yml` | `~/.config/lazygit/config.yml` | `dev` | lazygit theme, with delta as diff renderer |
| `giteditor` | `~/.local/bin/giteditor` | `dev` | Opens Neovim (`nvim-git` config) in a floating tmux pane |
| `gitignore` | - | - | Global ignore patterns \* |
| `template` | - | - | Commit message template: commit types and emojis |
| `hooks/pre-commit` | - | - | Scans staged changes for secrets with gitleaks |

Files without a link are referenced by `config` directly from `~/.dotfiles/git`.

> \* Get more gitignore patterns here: [github/gitignore](https://github.com/github/gitignore/)

## Features
- **Diffs**: [difftastic](https://github.com/Wilfred/difftastic) for `git diff`,
  [delta](https://github.com/dandavison/delta) as pager and in interactive staging
- **Signed commits** with GPG, except on servers
- **Secret scanning** before every commit, when gitleaks is installed. `core.hooksPath` is global, so hooks
  in a repository's own `.git/hooks` do not run
- **Pull with rebase**, with autostash, autosquash and `updateRefs` for stacked branches
- **Push** sets the upstream branch automatically and includes annotated tags
- **`gh:` and `cb:` shorthands** for GitHub and Codeberg over SSH: `git clone gh:user/repo`
- **rerere** remembers and reapplies conflict resolutions

## Identities and overrides
`config` sets the default identity and includes two optional files. Git ignores
them when they do not exist:

| File | Applies to |
|---|---|
| `~/.dotfiles-work/git/config` | Repositories under `~/workspace/corp/` |
| `~/.config/git/profile` | The whole machine |

## Aliases
| Alias | Action |
|---|---|
| `s` | Short status |
| `l` | Compact graph of the last 15 commits, without merges |
| `last` | Last commit |
| `hist` | Log with the files changed in each commit |
| `co`, `ci`, `br` | `checkout`, `commit`, `branch` |
| `c` | Clone with submodules |
| `stage`, `unstage` | Add everything to the index, or remove it from there |
| `amend`, `fixup`, `squash` | Commit variations |
| `df`, `dc` | Diff of the working tree, diff of the index |
| `pf` | Push with `--force-with-lease` |
| `undo`, `undocommit` | Undo the last commit and keep the changes |
| `undoall` | :warning: Discard all uncommitted changes to tracked files |
| `dm` | Delete branches already merged into the current one |
| `type`, `dump` | Type and content of a git object |

Some commands are scripts in [`bin/`](../bin):

| Command | Action |
|---|---|
| `git st` | Status with a diffstat per file |
| `git lg` | Graph of the last 5 commits, with signature status |
| `git tl` | lazygit log in a tmux popup |
| `git repo-name` | Name of the current repository |

## Requirements
- `delta` and `difftastic`, installed by the `base` module
- `gitleaks` and `lazygit`, installed by the `dev` module. Without
  `gitleaks`, the pre-commit hook prints a warning and skips the scan
- `tmux` and `nvim`, used by `giteditor`
- A GPG key, or `commit.gpgsign = false` in `~/.config/git/profile`
