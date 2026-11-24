# AI Agent Integration: Architecture & Overview

Sharphy connects to modern AI coding assistants using the open **Model Context Protocol (MCP)** specification over standard input/output (`stdio`) using JSON-RPC 2.0 frames.

---

## 🏗️ Architecture & Communication Flow

```
┌────────────────────────────┐
│      AI Coding Agent       │  (Cursor, Claude Code, Windsurf, Claude Desktop)
│   (LLM Reasoning Loop)     │
└─────────────┬──────────────┘
              │  Standard JSON-RPC 2.0 over Stdio
              ▼
┌────────────────────────────┐
│       Sharphy.Server       │  Model Context Protocol Dispatcher
│    (10 MCP Tools Host)     │  Sub-1,000 Token Optimization Bounds
└─────────────┬──────────────┘
              │  Collectible ALC (`isCollectible: true`)
              ▼
┌────────────────────────────┐
│        Sharphy.Core        │  Low-Level CLR Diagnostic & Forensics Engines
├────────────────────────────┤
│ • Microsoft ClrMD          │  Dump RCA, Heap Segments, SyncBlocks
│ • ICSharpCode.Decompiler   │  ILSpy CIL-to-C# Source Decompilation
│ • Mono.Cecil               │  ECMA-335 Metadata Inspection & CIL Diff/Patch
└────────────────────────────┘
```

---

## 🔌 Supported AI Clients

Sharphy is tested and verified across all major MCP-compliant development environments:

| Client Environment | Configuration File | Supported Platform |
| :--- | :--- | :--- |
| **Cursor** | `~/.cursor/mcp.json` or Project `.cursor/mcp.json` | Windows, macOS, Linux |
| **Claude Desktop** | `claude_desktop_config.json` | Windows, macOS |
| **Claude Code (CLI)**| CLI Command (`claude mcp add ...`) | Windows, macOS, Linux |
| **Windsurf (Codeium)**| `~/.codeium/windsurf/mcp_config.json` | Windows, macOS, Linux |
| **Continue.dev** | `~/.continue/config.json` | VS Code & JetBrains IDEs |

---

## ⚡ Universal Configuration Pattern

Every MCP client executes the Sharphy CLI tool as a background process communicating over `stdio`. The universal configuration syntax is:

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

> **Note:** If `sharphy` is installed via `dotnet tool install -g Sharphy.Cli`, ensure your user dotnet tools directory (e.g., `~/.dotnet/tools` or `%USERPROFILE%\.dotnet\tools`) is included in your system's `PATH`.

---

## 📋 The 10 Available MCP Tools

Once connected, your AI assistant immediately gains access to these 10 forensic tools:

1. **`sharphy_analyze_dump`**: Root Cause Analysis on Windows `.dmp` and Linux ELF core dumps.
2. **`sharphy_inspect_heap`**: Traversal of GC segments, generation breakdown, LOH fragmentation, and pinned handles.
3. **`sharphy_deadlock_detector`**: SyncBlock cache traversal and circular Wait-For Graph (WFG) detection.
4. **`sharphy_decompile_method`**: CIL bytecode reconstruction into modern, readable C# using ILSpy.
5. **`sharphy_diff_assemblies`**: Line-by-line unified CIL bytecode diffing between assembly versions.
6. **`sharphy_inspect_metadata`**: ECMA-335 tables decoding (TypeDef, MethodDef, FieldDef, custom attributes).
7. **`sharphy_clean_obfuscation`**: CFG switch-flattening deobfuscation and NOP sled trimming.
8. **`sharphy_extract_tokens`**: Sandboxed token extraction in an isolated `AssemblyLoadContext`.
9. **`sharphy_patch_il`**: Bytecode instruction patching and modified binary re-emission.
10. **`sharphy_generate_wrapper`**: Zero-overhead strongly-typed wrapper codegen via `[UnsafeAccessor]`.
