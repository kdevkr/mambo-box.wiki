## Don't use Fine-grained PAT

Use classic token in Organization

## Error: exec: "docker": executable file not found in $PATH

```sh
> which docker
/usr/local/bin/docker
```

```json
{
  "mcpServers": {
    "github-mcp-server": {
      "command": "/usr/local/bin/docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "$classic_token"
      }
    }
  }
}
```