# dotfiles

This repository contains my configuration files managed by [chezmoi](https://www.chezmoi.io).

## Installing dotfiles on a new machine

```sh
chezmoi init --apply git@github.com:lbirkert/dotfiles.git
```

## Updating dotfiles

```sh
git pull --rebase
chezmoi -v apply
```
