# Reported slash-command behavior

These are community reports, not results verified here. Behavior may vary by version.

Source: https://github.com/anthropics/claude-agent-sdk-python/issues/120

In a December 5, 2025 comment, costiash linked a notebook and reported that /compact, /cost, /context and /todos produced output in SDK tests.
The same report says /help was not recognized and /clear returned an initialization message without resetting context. An earlier commenter reported /clear worked; the accounts differ.

For custom commands, the discussion recommends project cwd and project in setting_sources. Related proposal: https://github.com/anthropics/claude-agent-sdk-python/pull/881

Use [the investigation checklist](slash-command-test-plan.md) to record reproducible results without exposing credentials or private output.
