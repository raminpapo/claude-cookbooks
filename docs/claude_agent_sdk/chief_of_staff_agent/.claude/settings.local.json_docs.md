# Documentation: settings.local.json

## File Metadata

- **Path:** `claude_agent_sdk/chief_of_staff_agent/.claude/settings.local.json`
- **Size:** 800 bytes
- **Lines:** 38
- **Type:** application/json

## Original Source

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [],
    "deny": []
  },
    "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/script-usage-logger.py"
          }
        ]
      },
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/report-tracker.py"
          }
        ]
      },
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/report-tracker.py123"
          }
        ]
      }
    ]
  }
}

```

## High-Level Overview

This is a configuration file.

**Configuration keys:** $schema, permissions, hooks



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- No test framework detected
- No specific test execution instructions available
