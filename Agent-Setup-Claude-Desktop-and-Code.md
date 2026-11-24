# Integrating Sharphy with Claude Desktop & Claude Code CLI

Anthropic's **Claude Desktop** and **Claude Code CLI** provide first-class support for the Model Context Protocol (MCP).

---

## 💻 1. Claude Desktop Setup

### Configuration Location:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

### Configuration Content:
Edit or create `claude_desktop_config.json` and add the `sharphy` server entry:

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

> **Tip:** If `sharphy` is not recognized, supply the absolute path to your global dotnet tool, for example on Windows: `C:\\Users\\<username>\\.dotnet\\tools\\sharphy.exe`.

Restart Claude Desktop. You will see the **hammer icon** 🔨 indicating that Sharphy's 10 tools are active and ready.

---

## ⚡ 2. Claude Code CLI Setup

[Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) is Anthropic's official terminal agent. You can connect Sharphy with a single command!

### One-Line Setup:
```bash
claude mcp add sharphy -- sharphy mcp start
```

Or using the standard dotnet tool execution:
```bash
claude mcp add sharphy -- dnx Sharphy.Cli --yes
```

### Verify Connection:
Run the list command inside your terminal:
```bash
claude mcp list
```
You should see `sharphy` listed with status `Connected`.

---

## 🔍 Verification Prompt

Open a new conversation in Claude Desktop or Claude Code and type:
```text
List all tools provided by Sharphy and tell me how you can diagnose a .NET crash dump.
```
Claude will query the server capabilities and summarize how it uses `sharphy_analyze_dump`, `sharphy_inspect_heap`, and `sharphy_deadlock_detector`.
