# NVIM-Sandbox

A sandbox repo to explore NeoVim features and plugins.

## Setup

1. Clone this repo under `~/.config/nvim-sandbox` (alternative: clone this repo anywhere you want, and create a symlink at `~/.config/nvim-sandbox`)
```bash
# Option 1
git clone --depth 1 https://github.com/laurentvees/nvim-sandbox ~/.config/nvim-sandbox
```
```bash
# Option 2
# do this in your current path
git clone --depth 1 https://github.com/laurentvees/nvim-sandbox
ln -sfn "$PWD" ~/.config/nvim-sandbox
```
2. Try out the sandbox
```
NVIM_APPNAME=nvim-sandbox nvim
```
3. Create an alias in your `.bashrc`
```
alias svim='NVIM_APPNAME=nvim-sandbox nvim'
```
