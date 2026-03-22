# mcp-speak-when-done — Design Spec

## Overview

Repackage the `speech.sh` Python MCP server as `mcp-speak-when-done` — a PyPI-published MCP tool that instructs AI agents to speak a brief summary of every response out loud. Installable via `uvx mcp-speak-when-done`.

## Goals

- Publish as a `uv`-installable PyPI package
- Single tool that agents call at the end of every response
- Smart provider defaults based on API key prefix
- Proper cache management using platform-standard directories
- Proxy mode for remote Claude setups (audio plays locally)
- Clean up legacy shell scripts

## Package Structure

```
mcp-speak-when-done/
├── mcp_speak_when_done.py  # All logic (~250 lines)
├── pyproject.toml           # Metadata, deps, entry point
├── README.md                # User-facing docs
├── LICENSE                  # GPL
├── CLAUDE.md                # Dev guidance
└── .gitignore
```

### Entry Point

`pyproject.toml` defines:

```toml
[project]
name = "mcp-speak-when-done"
dependencies = ["mcp[cli]", "httpx", "platformdirs"]
requires-python = ">=3.10"

[tool.setuptools]
py-modules = ["mcp_speak_when_done"]

[project.scripts]
mcp-speak-when-done = "mcp_speak_when_done:main"
```

The module is named `mcp_speak_when_done.py` (not `server.py`) to avoid namespace collisions with other packages. The `py-modules` directive is required for setuptools to find a bare `.py` file (no package directory).

`main()` parses CLI arguments via `argparse`:
- `--transport` (`stdio` or `sse`, default `stdio`)

Port configuration for SSE mode uses the `FASTMCP_PORT` env var (SDK built-in, default `8000`). No `--port` flag needed.

Because FastMCP's port is set at construction time, `main()` creates the `FastMCP` instance, registers the tool, then calls `mcp.run(transport=args.transport)`.

Users configure MCP as:

```json
{
  "mcpServers": {
    "speak-when-done": {
      "command": "uvx",
      "args": ["mcp-speak-when-done"],
      "env": { "OPENAI_API_KEY": "your-api-key" }
    }
  }
}
```

## The Tool

**Name:** `speak_when_done`

**Description (seen by the agent):**

> Speak a brief summary of your response out loud. Call this at the end of EVERY response. Summarize what you said in 1-3 short sentences — shorter is better. If your response is a question, speak the question only, not the suggested answers. Keep it natural and conversational.

**Parameters:**

| Parameter | Type   | Required | Default        |
|-----------|--------|----------|----------------|
| text      | string | yes      | —              |
| voice     | string | no       | auto-detected  |
| speed     | float  | no       | 1.0            |

**Return value:** `"Done"` (always, even on failure — to not disrupt the agent).

The tool function must be named `speak_when_done` so FastMCP auto-registers it with that name (proxy mode forwards by tool name).

## Smart Defaults & Provider Detection

Detect provider from API key prefix:

| Key prefix | Provider | Model                       | Voice        | API URL                                        |
|------------|----------|-----------------------------|--------------|-------------------------------------------------|
| `gsk_`     | Groq     | `canopylabs/orpheus-v1-english` | `troy`  | `https://api.groq.com/openai/v1/audio/speech` |
| (other)    | OpenAI   | `tts-1`                        | `alloy` | `https://api.openai.com/v1/audio/speech`       |

All defaults are overridable via environment variables.

### Environment Variables

| Variable            | Description          | Default                 |
|---------------------|----------------------|-------------------------|
| `OPENAI_API_KEY`    | API key (required)   | —                       |
| `SPEECH_VOICE`      | Voice name           | auto-detected from key  |
| `SPEECH_SPEED`      | Speech speed         | `1.0`                   |
| `SPEECH_MODEL`      | TTS model            | auto-detected from key  |
| `SPEECH_API_URL`    | API endpoint         | auto-detected from key  |
| `SPEECH_MAX_RETRIES`| Retry count          | `3`                     |
| `SPEECH_TIMEOUT`    | Request timeout (s)  | `30`                    |
| `SPEECH_PROXY_URL`  | Proxy target (SSE)   | — (unset = direct mode) |
| `SPEECH_PROXY_TIMEOUT` | Proxy timeout (s)  | `10`                    |

## Cache Management

**Location:** `platformdirs.user_cache_dir("mcp-speak-when-done")`
- macOS: `~/Library/Caches/mcp-speak-when-done/`
- Linux: `~/.cache/mcp-speak-when-done/`
- Windows: `~\AppData\Local\mcp-speak-when-done\Cache\`

**Strategy:**
- Cache key: SHA256 of `text + voice + speed + model`, 12-char hex prefix
- File pattern: `speech_{hash}.wav`
- Cleanup: on every tool invocation, delete files older than 24 hours

## Proxy Mode (Remote Use)

When `SPEECH_PROXY_URL` is set, the server acts as a proxy:

- Instead of calling the TTS API directly, it connects to the remote MCP server using `mcp` SDK's `ClientSession` over SSE, and calls the `speak_when_done` tool on it
- The tool handler is `async` to support the SSE client connection
- On connection failure or timeout (10s, configurable via `SPEECH_PROXY_TIMEOUT`), returns `"Done"` silently — the agent is not disrupted
- No local TTS, no local cache needed on the proxy side
- The proxy side does not need an API key — the local machine (running the full server) handles TTS

### Setup

**Local machine** (has speakers, has API key):

```bash
OPENAI_API_KEY="your-key" mcp-speak-when-done --transport sse --port 8000
```

**SSH tunnel** (forward remote port to local):

```bash
ssh -R 8000:localhost:8000 remote-server
```

**Remote Claude config:**

```json
{
  "command": "uvx",
  "args": ["mcp-speak-when-done"],
  "env": { "SPEECH_PROXY_URL": "http://localhost:8000/sse" }
}
```

## Logging

Stderr only via Python `logging` module. No log files, no rotation. MCP framework captures stderr.

## Error Handling

- API failures: retry with exponential backoff (max 3 retries, capped at 8s wait)
- All errors caught at the tool level — always return `"Done"` string to not break the agent
- Errors logged to stderr for debugging

## Repo Cleanup

**Delete:**
- `speech.sh`, `mcp.sh` — legacy shell scripts
- `TODO.md` — outdated
- `.mcp.json` — user-specific
- `logs.txt`, `logs.txt.old`, `speech_logs.txt`, `speech_logs.txt.old` — old logs
- `logs/` directory, stray `speech_req_*.log` files
- `temp_audio/` — old cache location
- `.venv/` — local virtual environment (should not be in repo)

**Keep & update:** `README.md`, `CLAUDE.md`, `.gitignore`, `LICENSE`

**Rename:** `server.py` → `mcp_speak_when_done.py`

**Create:** `pyproject.toml`

## Dependencies

- `mcp[cli]` — Official Anthropic MCP Python SDK (includes FastMCP as `mcp.server.fastmcp` and `ClientSession` for proxy mode)
- `httpx` — HTTP client for TTS API calls
- `platformdirs` — Cross-platform cache directory resolution

## Audio Format

All TTS requests use `response_format: "wav"` regardless of provider. This keeps caching simple (single file extension, no transcoding). WAV is universally supported by all audio players.
