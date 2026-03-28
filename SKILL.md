---
name: openclaw-bridge
description: Use curl to send chat messages to an OpenClaw gateway with OpenAI-compatible API. Use this skill whenever the user wants to chat with OpenClaw, interact with an OpenClaw instance, or make requests to an OpenAI-compatible API endpoint at openclaw.bringforthstudio.com or a similar OpenClaw gateway.
---

This skill sends messages to an OpenClaw gateway using the OpenAI chat completions API format via curl.

## Setup (One-time)

The user must set up their gateway token securely:

1. Create a file `~/.openclaw-gateway-token` containing just the gateway token:
   ```bash
   echo "your-gateway-token" > ~/.openclaw-gateway-token
   chmod 600 ~/.openclaw-gateway-token
   ```

2. The skill will automatically read from this file. The agent never sees the token.

Optional env vars:
- `OPENCLAW_KEY_FILE` - path to the token file (defaults to `~/.openclaw-gateway-token`)
- `OPENCLAW_ENDPOINT` - API endpoint (defaults to `https://openclaw.bringforthstudio.com/v1/chat/completions`)
- `OPENCLAW_USER_ID` - user identifier for session continuity (defaults to "default")

## Sending a Message

Use the bundled helper script. Just pass your message as a natural language string:

```bash
"$SKILL_DIR/scripts/chat" "Hello, how are you?"
```

The script handles:
- Authentication (reads token from file)
- Session persistence (uses the `user` field to maintain OpenClaw session)
- Building the JSON payload
- Extracting the assistant's response
- Proper escaping for special characters (quotes, apostrophes, emojis)

## Clearing Session

To start a fresh OpenClaw session:

```bash
"$SKILL_DIR/scripts/chat" --clear
```

## How it works

1. Sends the message to the OpenClaw gateway with a `user` field
2. OpenClaw derives a stable session from the user field - the session persists automatically
3. Extracts and displays the assistant's response
4. No local history tracking needed - OpenClaw maintains the session state server-side

## Examples

**Chat naturally:**
```bash
"$SKILL_DIR/scripts/chat" "What's the weather like?"
"$SKILL_DIR/scripts/chat" "Actually, I'm in New York"
"$SKILL_DIR/scripts/chat" "What have we talked about?"
```

**With special characters:**
```bash
"$SKILL_DIR/scripts/chat" "Say \"hello world\""
"$SKILL_DIR/scripts/chat" "What's your favorite quote?"
```

**Clear session:**
```bash
"$SKILL_DIR/scripts/chat" --clear
```
