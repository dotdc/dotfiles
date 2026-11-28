# dotfiles

![Build Status](https://github.com/dotdc/dotfiles/actions/workflows/ci-build.yml/badge.svg)

## Description

My dotfiles, mainly used on Arch Linux.

## Features

- Backup your current dotfiles to `~/.bak`
- Creates dotfiles as symlinks to this repository
- Automatic install of Vundle & Vim plugins
- Automatic install of VScode extensions

## Requirements

Install the required packages, for Arch Linux:

```console
pacman -Sy git \
           ghostty \
           make \
           tmux \
           vim
```

For the Hyprland desktop (`make hyprland`):

```console
pacman -Sy hyprland \
           uwsm \
           hypridle \
           hyprlock \
           hyprlauncher \
           hyprpolkitagent \
           xdg-desktop-portal-hyprland \
           xdg-desktop-portal-gtk \
           waybar \
           mako \
           nautilus \
           grim \
           slurp \
           wl-clipboard \
           brightnessctl \
           playerctl \
           pavucontrol \
           network-manager-applet \
           blueman
```

Then pick the **Hyprland (uwsm-managed)** session from your display manager.

## Installation

Several installation options:

| Command         | Description                                           |
|-----------------|-------------------------------------------------------|
| `make dotfiles` | Backup current dotfiles in `~/.bak` & install theses  |
| `make hyprland` | Backup & install Hyprland, Waybar & autostart configs |
| `make vim`      | Configure Vim and install Vundle & Vim plugins        |
| `make vscode`   | Configure VScode & install extensions                 |
| `make all`      | Make all the above                                    |

## Example usage

```console
git clone https://github.com/dotdc/dotfiles.git
cd dotfiles
make dotfiles
```
