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
