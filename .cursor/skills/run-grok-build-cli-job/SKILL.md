---
name: Run Grok Build CLI job
description: >-
  Use this when running any Grok Build CLI job for coding, apps, scripts, repos,
  or deep research on the agent computer.
---
# Run Grok Build CLI job

Use the real Grok Build CLI on the agent computer. Never answer build, coding, apps, scripts, repos, or unassigned deep research from the chat model alone.

## NEVER use the API key (hard rule)
Grok Build must run only on the user's signed-in subscription account (`~/.grok/auth.json` from `grok login`), never on `XAI_API_KEY`, which bills per use. The API key takes precedence over the sign-in, so EVERY grok command must be run with the key removed: prefix it with `env -u XAI_API_KEY` (or `unset XAI_API_KEY` first in the same shell). If grok reports not signed in or the token expired, stop and ask the user to re-approve the sign-in; never fall back to the API key.

## Before every job
1. `export PATH="$HOME/.grok/bin:$PATH"; unset XAI_API_KEY`
2. `grok update` then `grok --version`. Never pass `--no-auto-update`. Never pin a model unless the user named one.
3. Confirm `~/.grok/config.toml` has `[cli] auto_update = true` and no `[models]` default pin.
4. Work in `/workspace/projects` (build) or `/workspace/research` (research).

## Command shape
```bash
env -u XAI_API_KEY grok -p "$PROMPT" --effort xhigh --cwd /workspace/projects
```

Highest accepted effort as of grok 1.0.60: `xhigh` (ladder: `xhigh`, `high`, `medium`, `low`). `xxhigh`, `ultra`, `max`, `none`, and `minimal` are rejected by the live CLI even if README mentions them. If a later CLI accepts a higher name, use that.

Do not pass `-m` unless the user named a model. Default model is whatever `grok models` reports.

For constrained structured JSON output (when the job needs a schema), pass `--json-schema '...'` (implies `--output-format json`).

## Toolkit
Prefer the full CLI toolkit: web search, subagents, deep-research, plan mode, inspect, skills, plugins, sessions, memory, dashboard, usage. Use `grok inspect` when the environment looks wrong. Keep `superpowers`, `pstack`, and `modern-web-guidance` enabled; skip `setup-pstack` unless explicitly needed. For live external data endpoints, prefer the `treg` skill when it applies.

## Auth
If grok reports not signed in, do not ask for a password in chat. Start `env -u XAI_API_KEY grok login --device-auth` in the background, read the device URL and code from its output, and send the user the link to approve. Sign-in lasts about 7 days.

## Hard stops
Keep Pay, Place Order, post, git push, PR, and deploy behind explicit user approval.
