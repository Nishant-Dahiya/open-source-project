# open-source-project

This is a newly created repository. I intend to find a problem and try to solve it here as an open-source project.

The project is at an early stage and does not yet have an implementation.

## Claude Agent SDK slash commands

Anthropic's open Python SDK issue #120, labeled help wanted, discusses slash commands that may behave differently from the interactive CLI.

Community-reported troubleshooting steps (not independently tested here):
- Check the SDK's initial message for available slash_commands.
- For custom commands in .claude/commands/, set cwd to the project and include project in setting_sources.
- Fully drain receive_response() before another query; early returns may leave the client in a bad state.

Source: https://github.com/anthropics/claude-agent-sdk-python/issues/120

Related open documentation PR: https://github.com/anthropics/claude-agent-sdk-python/pull/881
