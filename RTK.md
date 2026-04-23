> https://news.hada.io/topic?id=28245

```
brew install rtk
rtk init -g

# ~/.claude/settings.json
{
  "env": {
    "PATH": "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "rtk hook claude"
          }
        ]
      }
    ]
  },
}

rtk init --agent antigravity
mv .agents/rules/antigravity-rtk-rules.md ~/.gemini/antigravity/rules/antigravity-rtk-rules.md
```