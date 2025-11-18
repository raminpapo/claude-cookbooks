# Documentation: settings.json

## File Metadata

- **Path:** `skills/.claude/settings.json`
- **Size:** 878 bytes
- **Lines:** 30
- **Type:** application/json

## Original Source

```json
{
  "hooks": {
    "SessionStart": {
      "command": ".claude/hooks/session-start.sh",
      "description": "Verify Skills cookbook environment setup (SDK version, API key, directories)"
    },
    "PreToolUse": [
      {
        "command": ".claude/hooks/pre-write.sh",
        "description": "Warn before overwriting protected files (whl, plan, sample data)",
        "toolFilter": ["Write"]
      },
      {
        "command": ".claude/hooks/pre-bash.sh",
        "description": "Safety checks for bash commands (rm, pip install, jupyter)",
        "toolFilter": ["Bash"]
      }
    ]
  },
  "contextFiles": [
    "CLAUDE.md",
    "docs/skills_cookbook_plan.md"
  ],
  "projectInfo": {
    "name": "Skills Cookbook",
    "type": "jupyter-notebooks",
    "language": "python",
    "description": "Educational cookbook for Claude Skills API with progressive notebooks"
  }
}

```

## High-Level Overview

This is a configuration file.

**Configuration keys:** hooks, contextFiles, projectInfo



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- No test framework detected
- No specific test execution instructions available
