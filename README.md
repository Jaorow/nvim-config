

```
                _   ___     _____ __  __        ____ ___  _   _ _____ ___ ____
  ,_,          | \ | \ \   / /_ _|  \/  |      / ___/ _ \| \ | |  ___|_ _/ ___|
 (O,O)         |  \| |\ \ / / | || |\/| |     | |  | | | |  \| | |_   | | |  _
 (   )         | |\  | \ V /  | || |  | |     | |__| |_| | |\  |  _|  | | |_| |
--"-"------    |_| \_|  \_/  |___|_|  |_|      \____\___/|_| \_|_|   |___\____|
```
# My Neovim Config

Personal Neovim setup powered by [lazy.nvim](https://github.com/folke/lazy.nvim) and Lua.

## Install Neovim (macOS)

```sh
brew install neovim
```

## Install Neovim (Debian)

```sh
sudo apt install neovim
```

## Install This Config

Clone into your Neovim config directory (`~/.config/nvim`):

```sh
git clone https://github.com/jaorow/nvim ~/.config/nvim
```

## Terminal setup
I use `iterm2` with a nerd font installed to not mess up colors and have cool icons
if you dont want to use a nerd font toggle it off in the `init.lua`

## Nerd font
The nerd font i like to use currnetly is jetbrains mono
install it with `brew install --cask font-jetbrains-mono-nerd-font`
then change the text in iterm profile

## RUN

Open Neovim — plugins will install automatically:

```sh
nvim
```

## Extra steps
- install lazy git and better grep
    - `brew install ripgrep`
    - `brew install lazygit`
