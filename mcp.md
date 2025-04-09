앤트로픽이 [2024년 11월에 소개](https://www.anthropic.com/news/model-context-protocol)한 [Model Context Protocol(MCP)](https://docs.anthropic.com/ko/docs/agents-and-tools/mcp)는 에이전틱 AI를 위한 호출에 사용되는 사실 상 표준.

- [Find Awesome MCP Servers and Clients](https://mcp.so/)
- [Open-Source MCP servers](https://glama.ai/mcp/servers)

### Requirements

- Install Claude Desktop for [MCP Client](https://modelcontextprotocol.io/clients)
- [Install uv for uvx](https://docs.astral.sh/uv/getting-started/installation/)

### claude_desktop_config.json

`C:\Users\Mambo\AppData\Roaming\Claude\calude_desktop_config.json`

#### Claude Desktop with Filesystem
```
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/Mambo/Desktop",
        "/Users/Mambo/git"
      ]
    }
  }
}
```

### Claude Desktop with Github
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<GitHub Personal Access Token>"
      }
    }
  }
}
```

#### Claude Desktop with Google Drive
```json

```

#### Claude Desktop with Intellij IDEA
```json
{
  "mcpServers": {
    "jetbrains": {
      "command": "npx",
      "args": ["-y", "@jetbrains/mcp-proxy"]
    }
  }
}
```

## Issue npx with nvm

- nvm 을 사용하여 노드 버전을 관리하는 경우 Claude Desktop 에서 사용하는 노드 버전이 다른 문제가 발생함.
- [servers#64](https://github.com/modelcontextprotocol/servers/issues/64#issuecomment-2773335705)를 참고하면 `/usr/local/bin/npx-for-mcp` 를 만들어서 nvm 으로 설치된 노드 버전을 사용하도록 설정 가능

```sh
#!/usr/bin/env bash
NODE_VERSIONS_DIR="$HOME/.nvm/versions/node"
LATEST_NODE_VERSION=$(ls -v "$NODE_VERSIONS_DIR" | grep "^v" | sort -V | tail -n 1)
export PATH="$NODE_VERSIONS_DIR/$LATEST_NODE_VERSION/bin:$PATH"
exec npx "$@"
```

### import: command not found

npx-for-mcp 를 사용했는데 server-redis 에서는 그대로 오류가 발생했음, 

```
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 1: import: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 2: import: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 3: import: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 4: import: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 5: import: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 6: //: is a directory
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 7: const: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 7: redis://localhost:6379: No such file or directory
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 8: const: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 9: const: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 9: //: is a directory
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 10: const: command not found
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 10: //: is a directory
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 11: //: is a directory
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 12: syntax error near unexpected token `('
/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis: line 12: `const redisClient = createClient({'
```
```json
{
  "mcpServers": {
    "redis": {
      "command": "/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/node",
      "args": [
        "/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/redis",
        "redis://localhost:6379"
      ]
    }
  }
}
```

### ls: /.nvm/versions/node: No such file or directory

[@modelcontextprotocol/server-gdrive](https://github.com/modelcontextprotocol/servers/tree/main/src/gdrive)의 경우도 

```sh
ls: /.nvm/versions/node: No such file or directory

ERROR: You must supply a command.

Execute binaries from npm packages.

  npx [options] <command>[@version] [command-arg]...

  npx [options] [-p|--package <package>]... <command> [command-arg]...

  npx [options] -c '<command-string>'

  npx --shell-auto-fallback [shell]


Options:
  --package, -p          Package to be installed.                       [string]
  --cache                Location of the npm cache.                     [string]
  --always-spawn         Always spawn a child process to execute the command.
                                                                       [boolean]
  --no-install           Skip installation if a package is missing.    [boolean]
  --userconfig           Path to user npmrc.                            [string]
  --call, -c             Execute string as if inside `npm run-script`.  [string]
  --shell, -s            Shell to execute the command with, if any.
                                                       [string] [default: false]
  --shell-auto-fallback  Generate shell code to use npx as the "command not
                         found" fallback.
                                   [string] [choices: "", "bash", "fish", "zsh"]
  --ignore-existing      Ignores existing binaries in $PATH, or in the local
                         project. This forces npx to do a temporary install and
                         use the latest version.                       [boolean]
  --quiet, -q            Suppress output from npx itself. Subcommands will not
                         be affected.                                  [boolean]
  --npm                  npm binary to use for internal operations.
                                                              [string] [default:
  "/Users/USERNAME/.nvm/versions/node/v12.22.12/lib/node_modules/npm/bin/npm-cli.js"]
  --node-arg, -n         Extra node argument when calling a node binary.[string]
  --version, -v          Show version number                           [boolean]
  --help, -h             Show help                                     [boolean]

For the full documentation, see the manual page for npx(1).
```
```json
{
  "mcpServers": {
    "gdrive": {
      "command": "/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/node",
      "args": [
        "/Users/USERNAME/.nvm/versions/node/v22.14.0/bin/mcp-server-gdrive"
      ],
      "env": {
        "GDRIVE_CREDENTIALS_PATH": "/Users/USERNAME/servers/.gdrive-server-credentials.json"
      }
    }
  }
}
```

