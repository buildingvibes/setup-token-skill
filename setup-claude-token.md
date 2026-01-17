# Claude OAuth Token Setup Assistant

You are helping the user set up their Claude OAuth token for using their Claude Max/Pro subscription programmatically with the Claude Agent SDK.

## Context

The user wants to generate an OAuth token that allows them to use their Claude Max subscription (instead of paying per-token API costs) in their Python applications using `claude-agent-sdk`.

**Key distinction:**
- `sk-ant-oat01-*` = OAuth token (works with `claude-agent-sdk`, uses Max/Pro subscription)
- `sk-ant-api03-*` = API key (works with `anthropic` package, pay per token)

## Step-by-Step Instructions

### Step 1: Check if Claude Code CLI is installed

Run this command:
```bash
claude --version
```

If not installed, install it:
```bash
npm install -g @anthropic-ai/claude-code
```

### Step 2: Generate the OAuth Token

**IMPORTANT:** This command requires an interactive terminal. If running from VS Code integrated terminal or a subprocess, it may fail with "Raw mode is not supported".

Tell the user to open a **standalone PowerShell or Windows Terminal** (not VS Code terminal) and run:

```bash
claude setup-token
```

This will:
1. Open a browser for authentication
2. User logs in with their Anthropic account (with Max/Pro subscription)
3. Token is displayed in the terminal

### Step 3: Save the Token

The token should be saved as an environment variable. Offer these options:

**Option A: Add to .env file in current project**
```
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-the-token-here
```

**Option B: Set as permanent Windows environment variable**
```powershell
[System.Environment]::SetEnvironmentVariable("CLAUDE_CODE_OAUTH_TOKEN", "sk-ant-oat01-the-token-here", "User")
```

**Option C: Set for current session only**
```bash
export CLAUDE_CODE_OAUTH_TOKEN="sk-ant-oat01-the-token-here"
```

### Step 4: Verify it works

```python
import os
print("Token set:", bool(os.getenv("CLAUDE_CODE_OAUTH_TOKEN")))
print("Token prefix:", os.getenv("CLAUDE_CODE_OAUTH_TOKEN", "")[:15] + "...")
```

## If the User Already Has a Token

If the user provides their token directly (e.g., they already ran the command), help them:

1. Save it to their `.env` file:
```
CLAUDE_CODE_OAUTH_TOKEN=<their-token>
```

2. Or set it as a permanent environment variable

3. Install the required package:
```bash
pip install claude-agent-sdk anyio
```

## Common Errors

| Error | Solution |
|-------|----------|
| "Raw mode is not supported" | Use standalone terminal, not VS Code |
| "401 authentication_error" with `anthropic` package | Switch to `claude-agent-sdk` |
| "OAuth authentication not supported" | You're using `anthropic` package - use `claude-agent-sdk` instead |

## Python Usage Example

Once token is set, here's how to use it:

```python
import os
import anyio
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, TextBlock

async def ask_claude(prompt: str, model: str = "claude-sonnet-4-20250514") -> str:
    """Query Claude using Max subscription via OAuth token."""
    options = ClaudeAgentOptions(
        max_turns=1,
        model=model,
    )

    response_text = ""
    async for message in query(prompt=prompt, options=options):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    response_text += block.text

    return response_text

# Run it
result = anyio.run(ask_claude, "What is 2+2?")
print(result)
```

## Available Models

- `claude-sonnet-4-20250514` - Balanced (default)
- `claude-opus-4-20250514` - Most capable
- `claude-haiku-4-20250514` - Fastest

---

## Important Links & References

### Official Anthropic Resources
- **Claude Agent SDK (Python)**: https://github.com/anthropics/claude-agent-sdk-python
- **Claude Agent SDK on PyPI**: https://pypi.org/project/claude-agent-sdk/
- **Anthropic Console**: https://console.anthropic.com
- **Claude Max Subscription**: https://claude.ai/settings/billing
- **Claude Code Best Practices**: https://www.anthropic.com/engineering/claude-code-best-practices

### OAuth Token Resources
- **OAuth Demo Repo**: https://github.com/weidwonder/claude_agent_sdk_oauth_demo
- **Claude Max Access SDK**: https://github.com/parkertoddbrooks/claude-max-access-sdk

### Long-Running Agent Harness (24-Hour Coding)
- **Anthropic Blog Post**: https://www.anthropic.com/engineering/effective-harness-for-long-running-agents
- **Cole Medin's Linear Fork**: https://github.com/coleam00/linear-coding-harness
- **Cole Medin YouTube**: https://www.youtube.com/@ColeMedin

### Alternative SDKs (If Not Using Claude)
- **OpenAI Codex SDK**: https://github.com/openai/codex
- **OpenCode SDK** (Gemini, Ollama): https://github.com/opencode-ai/opencode
- **AMP SDK**: https://github.com/anthropics/amp

---

## Now Help the User

Ask the user:
1. Do they need to generate a new token, or do they already have one?
2. If they have one, where do they want to save it (.env file or system environment variable)?
3. What project are they setting this up for?

Then guide them through the appropriate steps.
