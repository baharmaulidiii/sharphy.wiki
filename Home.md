# Welcome to the Sharphy Knowledge Base & Forensic Playbook

[![NuGet Package](https://img.shields.io/badge/nuget-v1.1.2-blue?logo=nuget&logoColor=white)](https://www.nuget.org/profiles/baharmaulidiii)
[![NuGet Prefix Reserved](https://img.shields.io/badge/nuget-prefix%20reserved%20%E2%9C%94-004880?logo=nuget&logoColor=white)](https://www.nuget.org/profiles/baharmaulidiii)
[![Glama MCP Server](https://glama.ai/mcp/servers/baharmaulidiii/sharphy/badges/score.svg)](https://glama.ai/mcp/servers/baharmaulidiii/sharphy)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/baharmaulidiii/sharphy/blob/main/LICENSE)

> **Sharphy: CLR Intelligence & Runtime Forensic Bridge**  
> A native Model Context Protocol (MCP) server turning AI coding assistants (Cursor, Claude Code, Windsurf, Copilot) into deep .NET runtime diagnosticians, memory forensic analysts, and binary architects.

---

## 🎯 Purpose of This Wiki

While the [Official Documentation Portal](https://baharmaulidiii.github.io/sharphy) documents installation commands and formal API tool schemas, this **Wiki Knowledge Base** serves as an interactive engineering repository for:
1. **Real-World Incident Playbooks:** Step-by-step SRE runbooks showing how to capture Linux and Windows memory crash dumps in containerized clusters (Docker, Kubernetes) and perform Root Cause Analysis (RCA) with Sharphy.
2. **Deep CLR Runtime Mechanics:** Technical breakdowns of ThreadPool starvation, sync-over-async blockages, managed heap fragmentation (LOH/POH), and Monitor lock contention.
3. **Agent Integration Guides:** Ready-to-use configuration files and recommended system rules for Cursor, Claude Code, and Windsurf.

---

## 📚 Knowledge Base Map

```
┌────────────────────────────────────────────────────────────────────────┐
│                   SHARPHY WIKI KNOWLEDGE BASE MAP                      │
├──────────────────────────┬─────────────────────────────────────────────┤
│ 1. AGENT INTEGRATION     │ Setting up your AI Assistant                │
│                          │ • [Overview & Architecture](Agent-Integration-Overview) │
│                          │ • [Cursor Configuration](Agent-Setup-Cursor) │
│                          │ • [Claude Desktop & Code](Agent-Setup-Claude-Desktop-and-Code) │
│                          │ • [Windsurf & Other Clients](Agent-Setup-Windsurf-and-Others) │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 2. FORENSIC PLAYBOOKS    │ SRE Incident Response Runbooks              │
│                          │ • [Crash Dump Acquisition Guide](Playbook-Crash-Dump-Acquisition) │
│                          │ • [ThreadPool Starvation Triage](Playbook-ThreadPool-Starvation) │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 3. EXTERNAL RESOURCES    │ Official Distribution Links                 │
│                          │ • [Main GitHub Repository](https://github.com/baharmaulidiii/sharphy) │
│                          │ • [NuGet: Sharphy.Cli](https://www.nuget.org/packages/Sharphy.Cli) │
│                          │ • [Glama Directory Listing](https://glama.ai/mcp/servers/baharmaulidiii/sharphy) │
└──────────────────────────┴─────────────────────────────────────────────┘
```

---

## ⚡ Quick Start: 60-Second Setup

### 1. Install the Global CLI
Install the official global CLI tool via the .NET SDK (requires .NET 8.0 or newer):
```bash
dotnet tool install -g Sharphy.Cli
```

### 2. Connect Your Agent
Add the following entry to your AI agent's MCP configuration file (e.g., `~/.cursor/mcp.json` or `claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "sharphy": {
      "command": "sharphy",
      "args": ["mcp", "start"]
    }
  }
}
```

### 3. Ask Your Agent
Open your AI assistant and prompt:
> *"Inspect the memory crash dump at `/tmp/coredump.dmp` and find out which thread caused the unhandled exception and whether ThreadPool starvation occurred."*

Your agent will autonomously trigger `sharphy_analyze_dump` and present full root-cause analysis!
