## 파이썬 가상환경

- [Colab](https://colab.google/): 구글이 무료로 제공하는 주피터 노트북(Jupyter Notebook) 환경
- [Anaconda](https://www.anaconda.com/): 주피터 노트북 환경을 로컬에 실행하기 위한 프로그램
- [virtualenv, pip, venv, pyenv, pipenv...](https://stackoverflow.com/a/41573588)
- [Poetry: Python packaging and dependency management made easy](https://python-poetry.org/)
- PDM, Rye...
- [uv: Python packaging in Rust](https://astral.sh/blog/uv)

```sh
# Install uv on macOS.
$ curl -LsSf https://astral.sh/uv/install.sh | sh

# Use a specific Python version in the current directory:
$ uv python pin 3.12
Pinned `.python-version` to `3.12`
```