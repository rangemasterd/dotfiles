# dotfiles

Managed with [chezmoi](https://www.chezmoi.io/).

## Set up

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply rangemasterd
```

## Day to day

```bash
chezmoi edit ~/.zshrc      # edit the source copy
chezmoi diff               # preview
chezmoi apply              # write to $HOME
chezmoi cd && git commit -am "..." && git push
chezmoi update             # pull + apply on another machine
```

Machine-specific, untracked tweaks go in `~/.zshrc.local` and `~/.vimrc.local`.
