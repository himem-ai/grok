# HiMem — Grok Tool

Persistent memory for Grok via xAI tool calling.

## Setup

1. Get your API key at [himem.ai](https://himem.ai)
2. Open [Grok](https://grok.com) → Tools → Add tool
3. Point to: `https://grok.himem.ai/grok-plugin.json`
4. Authenticate with your `hm_live_...` key when prompted

## Live endpoint

Tool config: `https://grok.himem.ai/grok-plugin.json`

## Tools available

- `load_context` — load project memory
- `save_context` — save context
- `remember` / `recall` — key/value memory
- `search` — semantic search
- `get_threads` — thread management
- `status` — connection status
