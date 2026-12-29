# Slash command investigation checklist

This is a manual test plan, not a verified fix. It has not been run here.

Sources: https://github.com/anthropics/claude-agent-sdk-python/issues/120 and https://github.com/anthropics/claude-agent-sdk-python/pull/881

## Checks
1. Record OS, Python, SDK and CLI versions, cwd, setting_sources and the interface used.
2. Capture slash_commands from the SDK initialization message. Is the command listed?
3. For a harmless custom command in .claude/commands/, compare project cwd and project in setting_sources with the same setup without project. Record results.
4. Compare a built-in command in the CLI and SDK. Record message types, output and errors. Fully drain receive_response() before the next query.
5. For /clear, check whether context actually resets; an initialization message alone does not establish that.

## Report
Record status, expected and observed behavior, reproduction steps and configuration. Redact credentials, private paths and sensitive output.
