## Tools
- [Keka](https://www.keka.io) : File Archiver
- [Helm](https://github.com/thunkli/Helm) : Hosts Manager
- [iTerm2](https://www.iterm2.com/) : Terminal Emulator
  - [iTerm Color Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes)

## Homebrew : Package Manager for MacOS

```bash Bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew --version
Homebrew 2.4.8
Homebrew/homebrew-core (git revision 9232b; last commit 2020-07-24)
```

## Powerline Fonts
```bash Bash
git clone https://github.com/powerline/fonts.git --depth=1
cd fonts
./install.sh
cd ..
rm -rf fonts
```

## Iterm2
### Color Scheme
> https://github.com/Mayccoll/Gogh
```sh
bash -c  "$(curl -sLo- https://git.io/vQgMr)"
...
Enter OPTION(S) : 158

Theme: Solarized Dark
•••••••• ••••••••
```

### Oh My Zsh Theme
> https://github.com/romkatv/powerlevel10k
```sh
git clone https://github.com/romkatv/powerlevel10k.git $ZSH_CUSTOM/themes/powerlevel10k
vi ~/.zshrc
ZSH_THEME="powerlevel10k/powerlevel10k"
```

### Mouse Speed Scaling
```sh
defaults write .GlobalPreferences com.apple.mouse.scaling 6
```