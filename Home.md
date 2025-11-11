# **BashBard Documentation**  
### *The AI-Native, Zero-Trust, Self-Healing Terminal*

<div align="center">
<img width="1087" height="507" alt="image" src="https://github.com/user-attachments/assets/06ea2758-9c19-4055-9866-d1fec7c3a1ca" />

  <h3><b>Intelligence at the Core of Your Shell</b></h3>
  
  <p>
    <a href="#quick-start">Quick Start</a> • 
    <a href="#architecture">Architecture</a> • 
    <a href="#extending">Extending</a> • 
    <a href="#safety">Safety</a> • 
    <a href="#contributing">Contributing</a>
  </p>

  ![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
  ![LangGraph](https://img.shields.io/badge/LangGraph-State_Machine-orange)
  ![Gemini](https://img.shields.io/badge/LLM-Gemini-brightgreen?logo=google)
  ![Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)

  **Version:** `1.0.0` | **Updated:** November 11, 2025 — **09:28 PM EET** | **Location:** Cairo, Egypt
</div>

---

## Quick Start (30 Seconds)

```bash
# Install & run in one command
curl -sSL https://github.com/5afagy/BashBard/raw/main/install.sh | bash
```

```bash
# Launch the AI-powered terminal
BashBard
```
<img width="1087" height="231" alt="image" src="https://github.com/user-attachments/assets/6b766396-2412-4a88-b243-0703df7c00c5" />

```bash
# Try AI translation
/e show my public IP
# → curl ifconfig.me

# Try auto-repair
pytohn app.py
# → python app.py
```

> **No configuration needed** — works out of the box with Google Gemini (if `GOOGLE_API_KEY` is set).

---

## Table of Contents

- [Introduction](#introduction)
- [Key Features](#key-features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Basic Commands](#basic-commands)
- [Architecture](#architecture)
  - [Core Flow Diagram](#core-flow-diagram)
  - [Module Structure](#module-structure)
  - [LangGraph Workflow](#langgraph-workflow)
- [AI Repair & Replan](#ai-repair--replan)
  - [Auto-Repair Engine](#auto-repair-engine)
  - [Replan Mode (Planned)](#replan-mode-planned)
- [Safety Model](#safety-model)
  - [Blocked Dangerous Patterns](#blocked-dangerous-patterns)
  - [Sudo Command Whitelist](#sudo-command-whitelist)
  - [Custom Safety Rules](#custom-safety-rules)
- [Extending BashBard](#extending-bashbard)
  - [Add a New AI Node](#add-a-new-ai-node)
  - [Add a New LLM Provider](#add-a-new-llm-provider)
  - [Add a Custom Slash Command](#add-a-custom-slash-command)
- [Daemon & IPC](#daemon--ipc)
  - [Daemon Protocol](#daemon-protocol)
  - [Client SDK Usage](#client-sdk-usage)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Authors & License](#authors--license)

---

## Introduction

**BashBard is not a chatbot. It is a full AI-native terminal.**

It **intercepts every keystroke**, **understands your intent**, **repairs typos and errors**, and **enforces zero-trust safety** — **before** any command reaches `bash`.

> **You type. BashBard thinks. Only safe commands execute.**

### Why It Exists
| Problem | BashBard Solution |
|--------|-------------------|
| `rm -rf /` | **Blocked instantly** |
| `pytohn app.py` | **Auto-corrected to `python app.py`** |
| `/e "find large log files"` | **→ `find /var/log -size +100M`** |
| `curl site.com | sh` | **Requires explicit confirmation** |

---

## Key Features

| Feature | What It Does | Example |
|-------|-------------|--------|
| **Natural Language → Command** | Convert plain English (or Arabic) to shell | `/e اعرض الملفات الكبيرة` → `find . -size +100M` |
| **Auto-Repair Engine** | Fix typos, wrong commands | `gti status` → `git status` |
| **Zero-Trust Safety** | Block dangerous patterns | `rm -rf /`, `curl | bash` |
| **Full PTY Integration** | 100% native shell behavior | `vim`, `top`, `tmux`, `Ctrl+C` work |
| **Dry-Run Mode** | Preview before running | `/dry on` → shows command only |
| **Multilingual Support** | Arabic, English, French, etc. | Works in any language |
| **Daemon Mode** | Background AI service | For web, CI/CD, VS Code |
| **Plugin-Ready** | IPC via Unix socket | Extendable |

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/5afagy/BashBard.git
cd BashBard

# 2. Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. (Recommended) Install Google Gemini support
pip install langchain-google-genai

# 5. (Optional) Install OpenAI support
pip install langchain-openai
```

### Set Your API Key

```bash
# Google Gemini (default & recommended)
export GOOGLE_API_KEY=your_actual_api_key_here

# OR OpenAI
export OPENAI_API_KEY=sk-...
export LLM_PROVIDER=openai
```

> **Tip:** Add to `~/.bashrc` or `~/.zshrc` for persistence.

---

## Configuration

### `.env` File (User-Level)

```env
# LLM Provider
LLM_PROVIDER=google
GOOGLE_API_KEY=your_api_key_here
GOOGLE_MODEL=gemini-1.5-flash

# OR use OpenAI
# LLM_PROVIDER=openai
# OPENAI_API_KEY=sk-...
# OPENAI_MODEL=gpt-4o-mini

# Behavior Flags
DRY_RUN=0          # 1 = preview only
QUIET=0            # 1 = suppress AI feedback
STRICT_JSON=1      # 1 = force JSON from LLM
```

**Location:** `~/.local/share/bashbard/.env`

### Important File Locations

| Path | Purpose |
|------|--------|
| `~/.local/share/bashbard/.env` | User configuration |
| `~/.local/bin/BashBard` | Executable script |
| `/tmp/bashbard-<your-username>.sock` | Daemon communication socket |
| `~/.bashbard_history` | *(Future)* Session history |

---

## Basic Commands

| Command | Action | Example |
|--------|--------|--------|
| `/e <text>` | Convert natural language to shell | `/e list all Python files` |
| `/repair on` | Enable interactive auto-repair | Fix typos on failure |
| `/repair auto` | Auto-run fixes without asking | High-trust mode |
| `/repair off` | Disable repair | Manual only |
| `/dry on` | Preview commands only | Safe exploration |
| `/dry off` | Execute normally | Default |
| `/alias basic` | Add `ll`, `la`, `l` aliases | Convenience |
| `/help` | Show all commands | In-terminal help |
| `/quit` | Exit BashBard | Clean shutdown |

---

## Architecture

### Core Flow Diagram

```mermaid
graph TD
    A[User Types] --> B[terminal.py<br>PTY Input Loop]
    B --> C{Input Type?}
    C -->|Starts with /e| D[llm.py → Gemini/GPT]
    C -->|Normal Command| E[Direct Pass]
    D --> F[Generate candidate_command]
    E --> F
    F --> G[safety.py<br>Zero-Trust Scan]
    G -->|Safe| H[Execute in PTY]
    G -->|Risky| I[approval_gate<br>User Confirmation]
    H --> J[Capture stdout/stderr]
    J -->|exit ≠ 0| K[error_decision → from_error]
    J -->|exit = 0| L[Display Output]
```

### Module Structure

```
BashBard/
├── __main__.py          # Entry point: `python -m BashBard`
├── terminal.py          # PTY shell, input loop, UX
├── graph.py             # LangGraph state machine
├── llm.py               # LLM provider factory (Gemini, OpenAI, future: Ollama)
├── nodes.py             # AI logic: translate, repair, replan
├── safety.py            # Zero-trust scanner (regex + sudo whitelist)
├── state.py             # TypedDict session state
├── ux.py                # Rich UI: colors, labels, headers
├── daemon.py            # Background AI service (Unix socket)
├── client.py            # IPC client for daemon
└── install.sh           # One-click installer
```

### LangGraph Workflow (`graph.py`)

```text
Entry → router
├── /e → from_english → danger_check → approval_gate → run
├── failed cmd → from_error → danger_check → approval_gate → run
├── direct cmd → from_direct → run
└── run → error_decision → from_error (if failed)
```

---

## AI Repair & Replan

### Auto-Repair Engine

```mermaid
sequenceDiagram
    participant User
    participant BashBard
    participant Bash
    participant Gemini
    User->>BashBard: pytohn app.py
    BashBard->>Bash: pytohn app.py
    Bash-->>BashBard: command not found
    BashBard->>Gemini: "Fix: pytohn app.py" + error
    Gemini-->>BashBard: python app.py
    BashBard->>User: Run 'python app.py'? [y/N/e]
    User->>BashBard: y
    BashBard->>Bash: python app.py
```

### Replan Mode (Planned)

```bash
/replan deploy app to staging
# → AI returns 4-step plan
# 1. git checkout staging
# 2. git pull origin staging
# 3. docker build -t app:staging .
# 4. kubectl apply -f deploy.yaml
# Choose step [1-4], [e]dit, or [c]ancel:
```

---

## Safety Model (`safety.py`)

> **Every command is scanned before execution.**

### Blocked Dangerous Patterns

| Pattern | Risk Level | Example |
|--------|-----------|--------|
| `rm -rf /` | Critical | Root deletion |
| `:(){ :|:& };:` | Critical | Fork bomb |
| `curl * | sh` | High | Remote code execution |
| `dd if=* of=/dev/sd*` | Critical | Disk wipe |
| `> /etc/passwd` | High | System file overwrite |

### Sudo Command Whitelist

Only **safe** commands allowed with `sudo`:

```python
ALLOWED_WITH_SUDO = {
    "ls", "cat", "grep", "find", "ps", "top", "ss", "ip",
    "ping", "traceroute", "dig", "nslookup", "curl", "wget",
    "file", "stat", "df", "du", "free", "uname", ...
}
```

> `sudo vim /etc/hosts` → **BLOCKED**  
> `sudo ls /root` → **ALLOWED**

### Custom Safety Rules

Add to `safety.py`:

```python
DANGEROUS_PATTERNS.append(
    (r"\bmycommand\b.*--nuclear", "Custom high-risk flag")
)
```

---

## Extending BashBard

### Add a New AI Node

1. **Edit `nodes.py`**
   ```python
   def count_files(state: State) -> State:
       return {
           "candidate_command": "ls -1 | wc -l",
           "candidate_explanation": "Count files in current directory"
       }
   ```

2. **Edit `graph.py`**
   ```python
   g.add_node("count_files", count_files)
   g.add_edge("from_english", "count_files")
   ```

### Add a New LLM Provider

Edit `llm.py`:

```python
elif provider == "ollama":
    from langchain_ollama import ChatOllama
    return ChatOllama(model="llama3.2", temperature=0)
```

Set env:
```bash
export LLM_PROVIDER=ollama
```

### Add a Custom Slash Command

Edit `terminal.py`:

```python
elif cmd == "/count":
    print(f"Files: {subprocess.getoutput('ls -1 | wc -l')}")
```

---

## Daemon & IPC

### Daemon Protocol (JSON over Unix Socket)

**Request:**
```json
{
  "event": "preexec",
  "cmd": "/e show IP",
  "cwd": "/home/user"
}
```

**Response:**
```json
{
  "action": "replace",
  "command": "curl ifconfig.me",
  "explanation": "Get public IP",
  "require_confirmation": false
}
```

### Client SDK Usage

```python
from BashBard.client import DaemonClient

client = DaemonClient()
response = client.send({
    "event": "preexec",
    "cmd": "/e list large files",
    "cwd": "/var/log"
})
print(response)
```

---

## Advanced Features

| Feature | Status | ETA |
|-------|--------|-----|
| **Session Context Memory** | Planned | Q1 2026 |
| **Offline Mode (Ollama)** | In Development | Q4 2025 |
| **Pentester Mode** | Roadmap | 2026 |
| **Plugin SDK + Marketplace** | Planned | Q1 2026 |
| **Command Provenance & Audit** | In Progress | Soon |
| **Voice Input** | Roadmap | 2026 |

---

## Troubleshooting

| Issue | Solution |
|------|----------|
| **No AI response** | Check `GOOGLE_API_KEY` in env |
| **Safety blocks `sudo`** | Use whitelisted command (`sudo ls`) |
| **Terminal freezes** | Kill daemon: `pkill -f bashbard-daemon` |
| **Repair not working** | Run `/repair on` inside terminal |
| **Daemon not starting** | Remove stale socket: `rm /tmp/bashbard-*` |

---

## Roadmap

| **Q4 2025** | **Q1 2026** | **2026** |
|------------|------------|---------|
| Offline Mode (Ollama) | Plugin SDK | Pentester Mode |
| Web Dashboard (FastAPI + HTMX) | Context Memory | Voice Input |
| Command Audit Logs | Multi-Session Sync | Team Profiles |

---

## Contributing

1. **Fork** the repo
2. Create branch: `git checkout -b feature/your-idea`
3. Write **clean, documented, tested** code
4. Open **Pull Request** with:
   - **Why** this change
   - **How** it works
   - **Safety impact**

> **Focus Areas:** Safety, Multilingual, Plugins, Performance

---

## Authors & License

**Authors:** [Khafagy](https://github.com/5afagy) & [Elnaggar](https://github.com/hungryDev399)  
**Affiliated with:** [Cyber Force LLC](https://www.cyber-force.org/)  
**License:** [Apache 2.0](https://opensource.org/licenses/Apache-2.0)

> Built with **love** in **Egypt**

---

<div align="center">

## **BashBard: Your Shell, Now With Judgment.**

```bash
curl -sSL https://github.com/5afagy/BashBard/raw/main/install.sh | bash
```

<p align="center">
  <sub><b>Secure • Intelligent • Human-Centered Automation</b></sub>
</p>

</div>


