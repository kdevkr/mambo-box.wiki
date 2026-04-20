```sh
# $ORG = 조직명
# $ORG_MEMBER = 멤버명
git config --global url."https://$ORG_MEMBER@github.com/$ORG/".insteadOf "git@github.com:$ORG/"
git submodule update --init $ORG-common
```