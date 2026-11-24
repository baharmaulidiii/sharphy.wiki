# Integrating Sharphy with Cursor

[Cursor](https://cursor.com/) is an AI-first code editor designed for seamless pair-programming with large language models. Sharphy equips Cursor with native .NET runtime diagnostic capabilities.

---

## 🛠️ Step 1: Install Sharphy CLI

Install the official global CLI tool via the .NET SDK:
```bash
dotnet tool install -g Sharphy.Cli
```

Ensure the tool is accessible by running:
```bash
sharphy --version
```

---

## ⚙️ Step 2: Configure Cursor MCP Server

### Global Configuration (All Projects)
Open your Cursor global settings:
- **Windows:** `%APPDATA%\Cursor\User\globalStorage\rooveterinaryinc.cursor-mcp\mcp.json` or through Cursor Settings: `Cursor Settings` -> `Features` -> `MCP`.
- **macOS / Linux:** `~/.cursor/mcp.json`

Add the `sharphy` server entry:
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

### Alternative: Using Direct `dnx` / Dotnet Tool Execution
If you prefer not to add the dotnet tools folder to your global environment `PATH`, you can execute via the `dnx` runner or direct path:
```json
{
  "mcpServers": {
    "sharphy": {
      "command": "dnx",
      "args": ["Sharphy.Cli", "mcp", "start"]
    }
  }
}
```

---

## 🤖 Step 3: Recommended Cursor Rules (`.cursorrules`)

To maximize your agent's effectiveness, create a `.cursorrules` file in your repository root with these instructions:

```markdown
# Sharphy .NET Forensics & Diagnostics Rules

When troubleshooting .NET crashes, performance issues, or compiled assemblies:
1. Always prefer using Sharphy MCP tools over guessing or reading raw binary files.
2. If the user mentions a crash dump (.dmp or core dump), invoke `sharphy_analyze_dump` to extract the crashing thread stack trace and ThreadPool starvation metrics.
3. If investigating memory leaks or high RAM usage, call `sharphy_inspect_heap` to inspect GC generations, LOH/POH fragmentation, and pinned handles.
4. For multi-threading deadlocks or lock freezes, run `sharphy_deadlock_detector` to construct the circular Wait-For Graph.
5. When inspecting third-party compiled NuGet DLLs or assemblies without source code, use `sharphy_decompile_method` or `sharphy_inspect_metadata`.
```

---

## 💡 Example Prompts to Try in Cursor

- *"I have a crash dump at `C:\Dumps\crash.dmp`. Can you run root-cause analysis and tell me why the service terminated?"*
- *"We are experiencing a freeze under high load. Check `C:\Dumps\hang.dmp` for ThreadPool starvation or deadlocks."*
- *"Decompile the method `ProcessOrder` from `bin/Release/net8.0/BillingEngine.dll`."*
