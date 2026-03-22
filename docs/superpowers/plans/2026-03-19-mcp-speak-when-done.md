# mcp-speak-when-done Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Repackage the speech.sh Python MCP server as `mcp-speak-when-done`, a PyPI package installable via `uvx` that tells AI agents to speak a brief summary of every response.

**Architecture:** Single-module Python package (`mcp_speak_when_done.py`) with `pyproject.toml`. Uses FastMCP for MCP protocol, httpx for TTS API calls, platformdirs for cache location. Supports direct mode (local TTS + playback) and proxy mode (forward to remote MCP server over SSE).

**Tech Stack:** Python 3.10+, FastMCP (via `mcp[cli]`), httpx, platformdirs, argparse

**Spec:** `docs/superpowers/specs/2026-03-19-mcp-speak-when-done-design.md`

---

## Chunk 1: Repo Cleanup & Packaging Skeleton

### Task 1: Delete legacy files

**Files:**
- Delete: `speech.sh`
- Delete: `mcp.sh`
- Delete: `TODO.md`
- Delete: `.mcp.json`
- Delete: `logs.txt`, `logs.txt.old`, `speech_logs.txt`, `speech_logs.txt.old`
- Delete: `logs/` (entire directory)
- Delete: `temp_audio/` (entire directory)
- Delete: `speech_req_3_1773860796293196000_21316.log`
- Delete: `speech_req_3_1773862730240600000_4779.log`
- Delete: `speech_req_3_1773863406192856000_31756.log`
- Delete: `speech_req_4_1773863146799202000_4779.log`
- Delete: `speech_req_4_1773909522522057000_31756.log`

Note: `.venv/` is not tracked by git (in `.gitignore`), so no git action needed. `launch` is gitignored too.

- [ ] **Step 1: Rename LICENSE.md**

```bash
git mv LICENSE.md LICENSE
```

- [ ] **Step 2: Delete all legacy files**

```bash
git rm speech.sh mcp.sh TODO.md .mcp.json logs.txt logs.txt.old speech_logs.txt speech_logs.txt.old
git rm -r logs/
git rm -r temp_audio/
git rm speech_req_3_1773860796293196000_21316.log speech_req_3_1773862730240600000_4779.log speech_req_3_1773863406192856000_31756.log speech_req_4_1773863146799202000_4779.log speech_req_4_1773909522522057000_31756.log
```

Note: some of these files may be untracked (not in git). For untracked files, just `rm` them. For tracked files, use `git rm`. Check `git ls-files` first to see which are tracked.

- [ ] **Step 3: Rename server.py**

```bash
git mv server.py mcp_speak_when_done.py
```

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "chore: remove legacy shell scripts and rename server.py"
```

---

### Task 2: Create pyproject.toml

**Files:**
- Create: `pyproject.toml`

- [ ] **Step 1: Create pyproject.toml**

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "mcp-speak-when-done"
version = "1.0.0"
description = "MCP server that makes AI agents speak a brief summary of every response"
readme = "README.md"
license = "GPL-3.0-or-later"
requires-python = ">=3.10"
dependencies = [
    "mcp[cli]",
    "httpx",
    "platformdirs",
]

[project.urls]
Homepage = "https://github.com/j3k0/speech.sh"

[project.scripts]
mcp-speak-when-done = "mcp_speak_when_done:main"

[tool.setuptools]
py-modules = ["mcp_speak_when_done"]
```

- [ ] **Step 2: Commit**

```bash
git add pyproject.toml
git commit -m "chore: add pyproject.toml for PyPI packaging"
```

---

### Task 3: Update .gitignore

**Files:**
- Modify: `.gitignore`

- [ ] **Step 1: Replace .gitignore content**

```gitignore
# Python
__pycache__/
*.pyc
*.egg-info/
dist/
build/
.venv/

# Project
API_KEY
launch

# IDE
.idea/
.vscode/
```

- [ ] **Step 2: Commit**

```bash
git add .gitignore
git commit -m "chore: update .gitignore for Python package"
```

---

## Chunk 2: Core Module Rewrite

### Task 4: Rewrite mcp_speak_when_done.py — provider detection & config

**Files:**
- Modify: `mcp_speak_when_done.py`

This task rewrites the configuration section of the module with smart provider detection.

- [ ] **Step 1: Replace the entire file with the new module**

The full file content (written in one step since it's a rewrite of a single ~150-line file into ~250 lines):

```python
"""MCP server that makes AI agents speak a brief summary of every response."""

import argparse
import hashlib
import logging
import os
import shutil
import subprocess
import time
from pathlib import Path

import httpx
import platformdirs
from mcp.server.fastmcp import FastMCP

# ---------------------------------------------------------------------------
# Logging
# ---------------------------------------------------------------------------
log = logging.getLogger("mcp-speak-when-done")
logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(name)s] %(message)s")

# ---------------------------------------------------------------------------
# Provider detection & configuration
# ---------------------------------------------------------------------------
CACHE_MAX_AGE = 24 * 3600  # seconds


def _detect_provider(api_key: str) -> dict:
    """Return sensible defaults based on API key prefix."""
    if api_key.startswith("gsk_"):
        return {
            "model": "canopylabs/orpheus-v1-english",
            "voice": "troy",
            "api_url": "https://api.groq.com/openai/v1/audio/speech",
        }
    return {
        "model": "tts-1",
        "voice": "alloy",
        "api_url": "https://api.openai.com/v1/audio/speech",
    }


def _load_config() -> dict:
    """Load configuration from env vars with smart provider defaults."""
    api_key = os.environ.get("OPENAI_API_KEY", "")
    provider = _detect_provider(api_key)
    return {
        "api_key": api_key,
        "api_url": os.environ.get("SPEECH_API_URL", provider["api_url"]),
        "voice": os.environ.get("SPEECH_VOICE", provider["voice"]),
        "speed": float(os.environ.get("SPEECH_SPEED", "1.0")),
        "model": os.environ.get("SPEECH_MODEL", provider["model"]),
        "max_retries": int(os.environ.get("SPEECH_MAX_RETRIES", "3")),
        "timeout": int(os.environ.get("SPEECH_TIMEOUT", "30")),
        "proxy_url": os.environ.get("SPEECH_PROXY_URL", ""),
        "proxy_timeout": int(os.environ.get("SPEECH_PROXY_TIMEOUT", "10")),
    }


# ---------------------------------------------------------------------------
# Cache
# ---------------------------------------------------------------------------
CACHE_DIR = Path(platformdirs.user_cache_dir("mcp-speak-when-done"))
CACHE_DIR.mkdir(parents=True, exist_ok=True)


def _cleanup_old_files() -> int:
    """Remove cached audio files older than CACHE_MAX_AGE. Returns count removed."""
    count = 0
    cutoff = time.time() - CACHE_MAX_AGE
    for f in CACHE_DIR.glob("speech_*.wav"):
        try:
            if f.stat().st_mtime < cutoff:
                f.unlink(missing_ok=True)
                count += 1
        except OSError:
            pass
    if count:
        log.info("Cleaned up %d old audio files", count)
    return count


def _cache_path(text: str, voice: str, speed: float, model: str) -> Path:
    """Return a deterministic cache path based on input parameters."""
    key = f"{text} {voice} {speed} {model}"
    h = hashlib.sha256(key.encode()).hexdigest()[:12]
    return CACHE_DIR / f"speech_{h}.wav"


# ---------------------------------------------------------------------------
# TTS
# ---------------------------------------------------------------------------


def _generate_speech(text: str, voice: str, speed: float, cfg: dict) -> Path:
    """Call the TTS API (with retries) and return path to the audio file."""
    path = _cache_path(text, voice, speed, cfg["model"])
    if path.exists():
        log.info("Cache hit: %s", path.name)
        return path

    payload = {
        "model": cfg["model"],
        "input": text,
        "voice": voice,
        "speed": speed,
        "response_format": "wav",
    }
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {cfg['api_key']}",
    }

    last_error = None
    for attempt in range(cfg["max_retries"] + 1):
        if attempt > 0:
            wait = min(2 ** attempt, 8)
            log.info("Retry %d/%d in %ds…", attempt, cfg["max_retries"], wait)
            time.sleep(wait)
        try:
            log.info("API request attempt %d for: %s", attempt, text[:60])
            with httpx.Client(timeout=cfg["timeout"]) as client:
                resp = client.post(cfg["api_url"], json=payload, headers=headers)

            if resp.headers.get("content-type", "").startswith("application/json"):
                error_msg = resp.json().get("error", {}).get("message", resp.text)
                raise RuntimeError(f"API error: {error_msg}")

            resp.raise_for_status()
            path.write_bytes(resp.content)
            log.info("Audio saved: %s (%d bytes)", path.name, len(resp.content))
            return path

        except Exception as exc:
            last_error = exc
            log.warning("Attempt %d failed: %s", attempt, exc)

    raise RuntimeError(
        f"API call failed after {cfg['max_retries'] + 1} attempts: {last_error}"
    )


# ---------------------------------------------------------------------------
# Audio playback
# ---------------------------------------------------------------------------


def _find_player() -> str:
    """Find an available audio player."""
    for player in ("ffplay", "mplayer", "vlc"):
        if shutil.which(player):
            return player
    raise RuntimeError("No audio player found (tried ffplay, mplayer, vlc)")


def _play_audio(path: Path) -> None:
    """Play an audio file using the best available player."""
    player = _find_player()
    log.info("Playing %s with %s", path.name, player)

    if player == "ffplay":
        subprocess.run(
            ["ffplay", "-autoexit", "-nodisp", "-loglevel", "quiet", str(path)],
            stdin=subprocess.DEVNULL,
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
        )
    elif player == "mplayer":
        subprocess.run(
            ["mplayer", "-quiet", "-really-quiet", str(path)],
            stdin=subprocess.DEVNULL,
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
        )
    elif player == "vlc":
        subprocess.run(["open", str(path), "-a", "/Applications/VLC.app"])


# ---------------------------------------------------------------------------
# Proxy mode
# ---------------------------------------------------------------------------


async def _proxy_speak(text: str, voice: str, speed: float, cfg: dict) -> str:
    """Forward the speak request to a remote MCP server over SSE."""
    from mcp.client.session import ClientSession
    from mcp.client.sse import sse_client

    try:
        async with sse_client(cfg["proxy_url"], timeout=cfg["proxy_timeout"]) as (read, write):
            async with ClientSession(read, write) as session:
                await session.initialize()
                result = await session.call_tool(
                    "speak_when_done",
                    arguments={"text": text, "voice": voice, "speed": speed},
                )
                return result.content[0].text if result.content else "Done"
    except Exception as exc:
        log.warning("Proxy call failed (will return Done silently): %s", exc)
        return "Done"


# ---------------------------------------------------------------------------
# MCP Server
# ---------------------------------------------------------------------------

TOOL_DESCRIPTION = (
    "Speak a brief summary of your response out loud. "
    "Call this at the end of EVERY response. "
    "Summarize what you said in 1-3 short sentences — shorter is better. "
    "If your response is a question, speak the question only, not the suggested answers. "
    "Keep it natural and conversational."
)


def main():
    """Entry point for the mcp-speak-when-done command."""
    parser = argparse.ArgumentParser(description="MCP speak-when-done server")
    parser.add_argument(
        "--transport",
        choices=["stdio", "sse"],
        default="stdio",
        help="MCP transport (default: stdio)",
    )
    args = parser.parse_args()

    cfg = _load_config()
    mcp = FastMCP("speak-when-done")

    @mcp.tool(description=TOOL_DESCRIPTION)
    async def speak_when_done(
        text: str,
        voice: str = cfg["voice"],
        speed: float = cfg["speed"],
    ) -> str:
        try:
            if cfg["proxy_url"]:
                return await _proxy_speak(text, voice, speed, cfg)
            _cleanup_old_files()
            path = _generate_speech(text, voice, speed, cfg)
            _play_audio(path)
        except Exception as exc:
            log.error("speak_when_done failed: %s", exc)
        return "Done"

    mcp.run(transport=args.transport)


if __name__ == "__main__":
    main()
```

- [ ] **Step 2: Commit**

```bash
git add mcp_speak_when_done.py
git commit -m "feat: rewrite as mcp-speak-when-done with provider detection and proxy mode"
```

---

## Chunk 3: Documentation & Final Polish

### Task 5: Rewrite README.md

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace README.md with new content**

```markdown
# mcp-speak-when-done

An MCP server that makes AI agents speak a brief summary of every response out loud.

When installed, the agent sees a `speak_when_done` tool with instructions to call it at the end of every response with a 1-3 sentence spoken summary.

## Install

```bash
uvx mcp-speak-when-done
```

### Claude Desktop / Claude Code

Add to your MCP configuration:

```json
{
  "mcpServers": {
    "speak-when-done": {
      "command": "uvx",
      "args": ["mcp-speak-when-done"],
      "env": {
        "OPENAI_API_KEY": "your-api-key"
      }
    }
  }
}
```

Works with any OpenAI-compatible TTS API. The provider is auto-detected from your API key:

| Key prefix | Provider | Default model | Default voice |
|------------|----------|---------------|---------------|
| `gsk_`     | Groq     | canopylabs/orpheus-v1-english | troy |
| (other)    | OpenAI   | tts-1         | alloy         |

### Requirements

One audio player must be installed: `ffplay` (from ffmpeg), `mplayer`, or `vlc`.

## Configuration

All settings are optional environment variables:

| Variable            | Description          | Default                |
|---------------------|----------------------|------------------------|
| `OPENAI_API_KEY`    | API key (required)   | —                      |
| `SPEECH_VOICE`      | Voice name           | auto-detected from key |
| `SPEECH_SPEED`      | Speech speed         | `1.0`                  |
| `SPEECH_MODEL`      | TTS model            | auto-detected from key |
| `SPEECH_API_URL`    | API endpoint         | auto-detected from key |
| `SPEECH_MAX_RETRIES`| Retry count          | `3`                    |
| `SPEECH_TIMEOUT`    | Request timeout (s)  | `30`                   |

## Remote Use (SSH + SSE)

If you run Claude on a remote server but want audio on your local machine:

**1. On your local machine** (has speakers + API key):

```bash
OPENAI_API_KEY="your-key" mcp-speak-when-done --transport sse
```

This starts an SSE server on port 8000 (override with `FASTMCP_PORT`).

**2. SSH tunnel** from the remote server to your local machine:

```bash
ssh -R 8000:localhost:8000 remote-server
```

**3. On the remote server**, configure Claude with proxy mode:

```json
{
  "mcpServers": {
    "speak-when-done": {
      "command": "uvx",
      "args": ["mcp-speak-when-done"],
      "env": {
        "SPEECH_PROXY_URL": "http://localhost:8000/sse"
      }
    }
  }
}
```

No API key needed on the remote side. If your local machine is off, the tool silently returns success — Claude keeps working normally.

| Variable               | Description        | Default |
|------------------------|--------------------|---------|
| `SPEECH_PROXY_URL`     | SSE server URL     | — (unset = direct mode) |
| `SPEECH_PROXY_TIMEOUT` | Proxy timeout (s)  | `10`    |

## License

GPL-3.0-or-later
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: rewrite README for mcp-speak-when-done"
```

---

### Task 6: Update CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Replace CLAUDE.md with updated content**

```markdown
# CLAUDE.md

## Project Overview

mcp-speak-when-done is a PyPI-published MCP server that makes AI agents speak a brief summary of every response. It calls an OpenAI-compatible TTS API, caches audio locally, and plays it.

## Running

```bash
# Direct (stdio transport, default)
OPENAI_API_KEY="key" python mcp_speak_when_done.py

# SSE transport (for remote use)
OPENAI_API_KEY="key" python mcp_speak_when_done.py --transport sse

# Installed via uvx
uvx mcp-speak-when-done
```

There are no build steps, tests, or linters. The module is run directly.

## Architecture

Single file: `mcp_speak_when_done.py`

- **Provider detection** — auto-detects Groq (`gsk_` prefix) vs OpenAI from API key, sets model/voice/URL defaults
- **Config** — env vars override auto-detected defaults
- **Cache** — platform cache dir (`platformdirs`), SHA256-hashed filenames, 24h auto-cleanup
- **TTS** — httpx POST to OpenAI-compatible API with retry/backoff
- **Playback** — ffplay/mplayer/vlc
- **Proxy mode** — when `SPEECH_PROXY_URL` is set, forwards tool calls to a remote MCP server over SSE instead of doing local TTS
- **Entry point** — `main()` uses argparse for `--transport`, creates FastMCP instance, registers tool, runs server

## Key Design Decisions

- Tool always returns "Done" even on error (must not break the agent)
- FastMCP instance created inside `main()` (not module-level) because port is set at construction time
- Tool function named `speak_when_done` so FastMCP auto-registers it with that name (proxy mode forwards by name)
- WAV format forced for all providers (simplifies caching)

## Dependencies

`mcp[cli]`, `httpx`, `platformdirs`

## Packaging

- `pyproject.toml` with `[tool.setuptools] py-modules = ["mcp_speak_when_done"]`
- Entry point: `mcp-speak-when-done = "mcp_speak_when_done:main"`
- Published to PyPI, installed via `uvx mcp-speak-when-done`
```

- [ ] **Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update CLAUDE.md for mcp-speak-when-done"
```

---

### Task 7: Test the package locally

- [ ] **Step 1: Install in development mode**

```bash
uv venv --python python3 .venv
uv pip install --python .venv/bin/python -e "."
```

Expected: installs successfully with all deps.

- [ ] **Step 2: Verify entry point works**

```bash
.venv/bin/mcp-speak-when-done --help
```

Expected: shows argparse help with `--transport` option.

- [ ] **Step 3: Verify MCP initialization and tool listing**

```bash
timeout 5 bash -c '(echo '"'"'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'"'"'; echo '"'"'{"jsonrpc":"2.0","id":2,"method":"notifications/initialized"}'"'"'; echo '"'"'{"jsonrpc":"2.0","id":3,"method":"tools/list"}'"'"'; sleep 1) | OPENAI_API_KEY="test" .venv/bin/mcp-speak-when-done 2>/dev/null'
```

Expected: Two JSON lines — first is the `initialize` response with server capabilities, second is the `tools/list` response containing the `speak_when_done` tool with its description. Process exits after timeout.

- [ ] **Step 5: Commit any fixes if needed**

---

### Task 8: Build and verify distributable

- [ ] **Step 1: Build the package**

```bash
uv pip install --python .venv/bin/python build
.venv/bin/python -m build
```

Expected: creates `dist/mcp_speak_when_done-1.0.0.tar.gz` and `dist/mcp_speak_when_done-1.0.0-py3-none-any.whl`

- [ ] **Step 2: Verify the wheel contains the module**

```bash
unzip -l dist/mcp_speak_when_done-1.0.0-py3-none-any.whl | grep mcp_speak
```

Expected: shows `mcp_speak_when_done.py` in the wheel.

- [ ] **Step 3: Commit build artifacts to .gitignore if not already covered**

Verify `dist/` and `*.egg-info/` are in `.gitignore` (they should be from Task 3).
