# Hermes Agent — AI-Powered Development Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)

**Hermes Agent** is an open-source AI agent framework by Nous Research. It runs in your terminal, messaging platforms, and IDEs — executing tasks, writing code, managing systems, and automating workflows through natural language.

## 🚀 Quick Start

```bash
# Install
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# Start a chat session
hermes

# Or ask a single question
hermes chat -q "What's the weather in Berlin?"

# Setup wizard
hermes setup
```

## ✨ Features

| Capability | Description |
|-----------|-------------|
| **Multi-Provider** | OpenRouter, Anthropic, OpenAI, DeepSeek, local models & 15+ providers |
| **70+ Tools** | Code execution, file ops, web search, browser, GitHub, cron, delegation |
| **Skills System** | Self-improving procedural memory — learns from experience |
| **Memory** | Persistent cross-session context |
| **Multi-Platform** | Telegram, Discord, Slack, WhatsApp, Signal, Email, & 10+ more |
| **MCP Servers** | Extend with custom tools via MCP protocol |
| **Cron Jobs** | Scheduled autonomous tasks |
| **Sub-Agent Delegation** | Parallel task execution via sub-agents |
| **Profiles** | Isolated configs, sessions, and skills per project |

## 📦 Installation

### Linux / macOS

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

### Windows (WSL)

```bash
# Install WSL first, then:
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

### Verify Installation

```bash
hermes --version
hermes doctor
```

## 🎮 Usage

```
hermes                    Interactive chat
hermes chat -q "..."      Single query
hermes model              Pick model/provider
hermes gateway run        Start messaging gateway
hermes cron list          View scheduled jobs
hermes skills browse      Explore skill catalog
hermes doctor             Health check
```

## 🔧 Configuration

Edit `~/.hermes/config.yaml` or use the CLI:

```bash
hermes setup              Interactive config wizard
hermes auth add           Add API key / OAuth
hermes tools enable NAME  Enable a toolset (vision, web, browser, etc.)
```

## 🤝 Contributing

```bash
git clone https://github.com/NousResearch/hermes-agent
cd hermes-agent
pip install -e ".[dev]"
python -m pytest tests/
```

## 📚 Documentation

Full docs: [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
