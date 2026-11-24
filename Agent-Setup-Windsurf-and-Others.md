# Integrating Sharphy with Windsurf & Other MCP Clients

Sharphy is engineered to conform strictly to the standard **JSON-RPC 2.0 Model Context Protocol (MCP)** specification. This ensures compatibility across all modern MCP client platforms.

---

## 🌊 1. Windsurf (by Codeium)

[Windsurf](https://codeium.com/windsurf) is an agentic IDE that supports native MCP plugins via its global configuration file.

### Configuration Path:
- **Windows:** `%USERPROFILE%\.codeium\windsurf\mcp_config.json`
- **macOS / Linux:** `~/.codeium/windsurf/mcp_config.json`

### Configuration File:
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

Once saved, open the **Cascade** chat window in Windsurf. Cascade will detect Sharphy and automatically use its diagnostic tools when analyzing C# or .NET projects.

---

## 🚀 2. Continue.dev (VS Code & JetBrains)

[Continue](https://continue.dev/) is an open-source AI extension for Visual Studio Code and JetBrains IDEs.

### Configuration Path:
Open `~/.continue/config.json` and register Sharphy under the `experimental.modelContextProtocolServers` array:

```json
{
  "experimental": {
    "modelContextProtocolServers": [
      {
        "transport": {
          "type": "stdio",
          "command": "sharphy",
          "args": ["mcp", "start"]
        }
      }
    ]
  }
}
```

---

## 🔒 Security & Sandboxing Guarantee

Regardless of which AI client is utilized, Sharphy executes with strict zero-footprint production guardrails:
1. **Isolated Assembly Loading:** Inspecting or decompiling third-party assemblies executes within a collectible `AssemblyLoadContext` (`isCollectible: true`).
2. **Zero File Locks:** Analyzed binaries and PDBs are never locked on disk, allowing immediate rebuilds and deletions.
3. **Fail-Safe Exception Handling:** Malformed dumps or corrupted frames never crash the host MCP server process.
