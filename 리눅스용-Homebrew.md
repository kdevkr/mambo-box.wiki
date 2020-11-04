> https://docs.brew.sh/Homebrew-on-Linux

```bash
sudo apt-get install build-essential curl file git
test -d ~/.linuxbrew && eval $(~/.linuxbrew/bin/brew shellenv)
test -d /home/linuxbrew/.linuxbrew && eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
test -r ~/.bash_profile && echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.bash_profile
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.profile

brew --version
Homebrew 2.5.6
Homebrew/linuxbrew-core (git revision 086887; last commit 2020-10-16)
```