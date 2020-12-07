> https://docs.brew.sh/Homebrew-on-Linux

```zsh
git clone https://github.com/Homebrew/brew ~/.linuxbrew/Homebrew
mkdir ~/.linuxbrew/bin
ln -s ~/.linuxbrew/Homebrew/bin/brew ~/.linuxbrew/bin
eval $(~/.linuxbrew/bin/brew shellenv)

brew --version
Homebrew 2.5.6
Homebrew/linuxbrew-core (git revision 086887; last commit 2020-10-16)
```