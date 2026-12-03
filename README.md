# dotfiles

This repository contains my dotfiles for setting up my machine on macOS.

# Usage

1. Install Command Line Tools
```bash
xcode-select --install
```
2. Install [Homebrew](https://brew.sh/)
3. Clone the repository
```bash
git clone https://github.com/zain-ahmed0/dotfiles ~/Developer/Personal/dotfiles
```
4. Install everything in the Brewfile
```bash
brew bundle --file=~/Developer/Personal/dotfiles/Brewfile
```
***If VSCode raises an error because the `code` command isn't found yet, open a new terminal and run the same command again, since it only installs what's missing***
5. Tell chezmoi where the repository is, then apply:
```bash
mkdir -p ~/.config/chezmoi
echo 'sourceDir = "/Users/$HOME/Developer/Personal/dotfiles"' > ~/.config/chezmoi/chezmoi.toml
chezmoi diff
chezmoi apply
```

# Future improvements

- Automate the installation process with a script
- Automate changing Mac settings and adding folders e.g Developer, dock layout
- Make this accessible for Windows/Linux
- Customise the _ icon in terminals
- Automate VSCode, 1Password and Ghostty settings
- Python, .NET SDKs installed added to Brewfile
- fnm/mise added to Brewfile
- Raycast settings