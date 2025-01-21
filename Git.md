#### Renaming a repository

In addition to redirecting web traffic, all git clone, git fetch, or git push operations targeting the previous location will continue to function as if made on the new location. However, to reduce confusion, we strongly recommend updating any existing local clones to point to the new repository URL. You can do this by using git remote on the command line:

```sh
# git remote set-url origin NEW_URL
git remote set-url origin git@github.com:[org-name]/[new-repo-name].git
```

- [Changing a remote repository's URL](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories#changing-a-remote-repositorys-url)

#### Update git submodule url

```sh
git submodule sync
git submodule update --init --recursive --remote
```

- [How to change a submodule URL](https://stackoverflow.com/a/914090)