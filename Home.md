# 🧠BashBard
### *The Intelligent PTY Terminal for Developers, Engineers, and Security Experts*

<img width="1205" height="444" alt="BashBard Logo" src="https://github.com/user-attachments/assets/257d3564-18c8-46ca-a1bb-7134a9662cec" />

> **BashBard is not a chat overlay. It’s a full AI-native terminal.**

It **intercepts every keystroke**, **understands intent**, **repairs errors**, and **enforces safety** — all **before** a command ever reaches `bash`.

Running on a **real PTY**, it preserves **100% of the native shell experience**:
- ANSI colors
- `Ctrl+C`, `Ctrl+Z`, `&`, `|`, `>`
- Job control
- Signal propagation
- Background processes

No wrappers. No emulation. **Just smarter, safer `bash`**.


## Why BashBard?

| You Type | BashBard Does |
|--------|---------------|
| `ls -z` | → `ls` (auto-repair) |
| `rm -rf /` | → **BLOCKED** (safety) |
| `/e "find large logs"` | → `find /var/log -size +100M` (intent) |
| `curl site.com | sh` | → **CONFIRM FIRST** (risk) |


## Table of Contents

- [Introduction](#introduction)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
  - [Launch Terminal](#launch-terminal)
  - [Basic Commands](#basic-commands)
- [Configuration](#configuration)
  - [`.env` Setup](#env-setup)
  - [File Locations](#file-locations)
- [System Architecture](#system-architecture)
  - [Core Flow Diagram](#core-flow-diagram)
  - [Module Structure](#module-structure)
- [AI Repair & Replan Logic](#ai-repair--replan-logic)
  - [Repair Sequence](#repair-sequence)
  - [Replan Mode](#replan-mode)
- [Safety Model](#safety-model)
  - [Blocked Commands](#blocked-commands)
  - [Custom Rules](#custom-rules)
- [Extending BashBard](#extending-bashbard)
  - [Add AI Node](#add-ai-node)
  - [Add LLM Provider](#add-llm-provider)
- [Advanced & Future Features](#advanced--future-features)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Authors & License](#authors--license)


## Introduction

**BashBard redefines the terminal.**

It’s the **first AI system that doesn’t just *suggest* commands** — it **thinks, fixes, and protects** at the **system level**.

Built for **real-world workflows**:
- **DevOps engineers** writing scripts under pressure
- **Security analysts** hunting threats in live environments
- **Sysadmins** managing critical infrastructure
- **Pentesters** chaining complex commands with confidence

> **No more typos. No more `rm -rf /`. No more blind `curl | sh`.**  
> **Just intent → safe, correct, auditable execution.**


## Key Features

| Feature | Description |
|--------|-------------|
| **Natural Language to Command** | `/e "list large log files"` → `find /var/log -size +100M` |
| **Auto-Repair Engine** | `ls -z` → `ls`, `pytohn app.py` → `python app.py` |
| **Safety Enforcement** | Blocks `rm -rf /`, fork bombs, `curl | sh` |
| **Full PTY Integration** | 100% `bash` compatibility |
| **Dry-Run Mode** | Preview before execution |
| **Context Awareness** | Learns from session, output, and goals |
| **LLM Flexibility** | Google Gemini *(default)* • OpenAI • *(Local models planned)* |


## Getting Started

### Launch Terminal

```bash
# Launch the AI-powered shell
BashBard

# Or via Python module
python -m BashBard
```

### Basic Commands

| Command | Action |
|--------|--------|
| `/e <request>` | Convert English to `bash` |
| `/repair on` | Enable interactive repair |
| `/repair auto` | Auto-fix & rerun |
| `/repair off` | Disable repair |
| `/dry on` | Enable preview mode |
| `/dry off` | Execute normally |
| `/alias basic` | Enable `ll`, `la`, `l` |
| `/help` | Show help |
| `/quit` | Exit |

**Example Session:**

```bash
/e show all .py files recursively
# AI → ls -R | grep '\.py$'

pytohn app.py
# AI → python app.py
```


## Configuration

### `.env` Setup

```env
LLM_PROVIDER=google
GOOGLE_API_KEY=your_api_key_here
GOOGLE_MODEL=gemini-1.5-flash
DRY_RUN=0
QUIET=0
```

**Use OpenAI instead:**

```env
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
```

### File Locations

| Path | Purpose |
|------|--------|
| `~/.local/share/bashbard/.env` | Configuration |
| `~/.local/bin/BashBard` | Executable |
| `~/.local/share/bashbard/logs/` | *(Future)* Logs |


## System Architecture

### Core Flow Diagram

```mermaid
graph TD
    A[User Input] --> B[terminal.py<br>PTY Layer]
    B --> C{Input Type?}
    C -->|Natural Language| D[nodes.py + llm.py<br>LLM Translation]
    C -->|Raw Command| E[Direct Pass]
    D --> F[Generate Command]
    E --> F
    F --> G[safety.py<br>Risk Analysis]
    G -->|Safe| H[Execute in PTY]
    G -->|Risky| I[User Confirmation]
    H --> J[Capture Output]
    J -->|Error| K[Auto-Repair → D]
    J -->|Success| L[Display Result]
```

### Module Structure

```
BashBard/
├── cli.py             → CLI entrypoint
├── terminal.py        → PTY shell (core)
├── graph.py           → LangGraph workflow
├── llm.py             → LLM provider interface
├── nodes.py           → AI nodes (translate, repair)
├── safety.py          → Risk detection & approval
├── state.py           → Session & memory
├── ux.py              → Feedback & visuals
├── daemon.py          → Background service
└── daemon_client.py   → IPC for daemon mode
```


## AI Repair & Replan Logic

### Repair Sequence

```mermaid
sequenceDiagram
    participant User
    participant BashBard
    participant Bash
    participant LLM
    User->>BashBard: ls -z
    BashBard->>Bash: Execute
    Bash-->>BashBard: invalid option -- z
    BashBard->>LLM: "Fix: ls -z" + error
    LLM-->>BashBard: ls
    BashBard->>User: Run 'ls'? [y/N]
    User->>BashBard: y
    BashBard->>Bash: ls
```

### Replan Mode

```bash
/replan "deploy app to staging"
# AI → 
# 1. git checkout staging
# 2. git pull origin staging
# 3. docker build -t app:staging .
# 4. kubectl apply -f deploy.yaml
```


## Safety Model

> **Every command is scanned before execution.**

### Blocked Commands

| Pattern | Risk |
|--------|------|
| `rm -rf /` | Root deletion |
| `:(){ :|:& };:` | Fork bomb |
| `curl * | sh` | Blind execution |
| `dd if=* of=/dev/sd*` | Disk wipe |
| `sudo rm -rf /` | Sudo deletion |

**Prompt on Risk:**

```bash
DANGEROUS COMMAND
Reason: Recursive delete from root
Run this command? [y/N]
```

### Custom Rules

Edit `safety.py`:

```python
if "dd if=" in cmd and "of=/dev/" in cmd:
    return danger("Potential device overwrite", category="Critical")
```


## Extending BashBard

### Add AI Node

1. Open `nodes.py`
2. Define new function:
   ```python
   def my_node(state):
       # logic
       return updated_state
   ```
3. Add to `graph.py` pipeline
4. Use via `/custom` or CLI flag

### Add LLM Provider

Extend `llm.py`:

```python
class OllamaProvider:
    def generate(self, prompt):
        # call Ollama API
        return response
```


## Advanced & Future Features

| Feature | Status | ETA |
|-------|--------|-----|
| **Context Memory** | Planned | Q1 2026 |
| **Offline Mode** | In Development | Q4 2025 |
| **Pentester Mode** | Roadmap | 2026 |
| **Plugin SDK** | Planned | Q1 2026 |
| **Command Provenance** | In Progress | Soon |


## Troubleshooting

| Problem | Solution |
|--------|----------|
| Terminal won’t start | `python --version` → **3.10+**<br>`pip install -r requirements.txt` |
| API key error | `cat ~/.local/share/bashbard/.env` |
| No repair | Check `/repair on`<br>Try `/repair auto` |
| Dry-run stuck | Use `/dry off` |
| Legacy mode | `python -m BashBard --legacy` |



## Roadmap

**Planned Milestones:**

- [ ] Multi-model orchestration
- [ ] Session persistence & history
- [ ] Plugin SDK + marketplace
- [ ] Offline/local model support
- [ ] Voice input & team profiles

> **Contributors and sponsors are welcome.**



## Contributing

1. **Fork** the repository
2. Create branch: `git checkout -b feature/your-idea`
3. Commit with **clear messages**
4. Push and open a **Pull Request**
5. Explain **why**, **how**, and **impact**

> **Mission:** Safety • Intelligence • Transparency



## Authors & License

**Author:** [Khafagy](https://github.com/5afagy)  
**Co-Developer:** Naggar  
**License:** [Apache 2.0](https://opensource.org/licenses/Apache-2.0)

> Built with ❤️ by Khafagy & Naggar  


<div align="center">

## BashBard, Intelligence Meets the Command Line.

*Your shell, now with a brain.*

[View on GitHub](https://github.com/5afagy/BashBard)

</div>
