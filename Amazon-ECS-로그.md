```sh
# 태그가 없는 (<none>) 이미지 삭제
docker rmi $(docker images -f "dangling=true" -q)
```