# my dotfiles

Use GNU Stow, and it will symlink the files to $HOME.

```
stow <directory-name>
```

If files already exist, it will fail, but can be solved using `--adopt`. Example:

```
stow zsh --adopt
```

The `--adopt` option will replace the contents of this repository with the "adopted" files content. Just use `git checkout .` to revert back to the repo content.

## Unfolding old symlinked directories

`.stowrc` sets `--no-folding`, so stow links individual files instead of whole
directories. Packages stowed before that may still have directory symlinks
(e.g. `~/.local/share/zsh -> .dotfiles/...`), which makes apps write files
like zsh history straight into the repo (they show up as untracked). To fix:

1. Unstow the affected packages: `stow -D apps zsh xserver`
2. Move the untracked files (`git status`) out of the repo to their place in
   `$HOME`, keeping any you want versioned.
3. Stow again: `stow apps zsh xserver`

There is no guarantee any of this will work.
