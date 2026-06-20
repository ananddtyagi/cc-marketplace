# Hermes Tweet

Hermes Tweet is a native Hermes Agent plugin for X/Twitter automation through
Xquik. It adds read-first social workflows, account context, trend reads,
monitors, webhooks, and approval-gated actions to Hermes Agent.

## Install

Install the plugin in Hermes Agent:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Hermes prompts for `XQUIK_API_KEY` during interactive install. For
non-interactive setup, set `XQUIK_API_KEY` in the Hermes runtime environment or
`~/.hermes/.env` before using authenticated reads.

## Use

Start with `tweet_explore` to find the catalog path you need, then call
`tweet_read` for read-only endpoints. Keep `tweet_action` disabled unless the
operator explicitly enables account-changing actions with
`HERMES_TWEET_ENABLE_ACTIONS=true`.

This marketplace entry also includes the `/hermes-tweet` Claude Code command
for install, configuration, and workflow guidance.
