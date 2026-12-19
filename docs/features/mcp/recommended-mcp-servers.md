---
description: Discover recommended MCP servers for Roo Code, including Context7. Learn how to install and configure MCP servers with step-by-step instructions.
keywords:
  - MCP servers
  - Context7
  - Roo Code MCP
  - MCP installation
  - MCP configuration
  - recommended servers
sidebar_label: Recommended MCP Servers
---

# Recommended MCP Servers

While Roo Code can connect to any Model Context Protocol (MCP) server that follows the specification, the community has already built several high-quality servers that work out-of-the-box. This page curates the servers we **actively recommend** and provides step-by-step setup instructions so you can get productive in minutes.

> We'll keep this list up-to-date. If you maintain a server you'd like us to consider, please open a pull-request.

---

## Context7

`Context7` is our first-choice general-purpose MCP server. It ships a collection of highly-requested tools, installs with a single command, and has excellent support across every major editor that speaks MCP.

### Why we recommend Context7

* **One-command install** – everything is bundled, no local build step.
* **Cross-platform** – runs on macOS, Windows, Linux, or inside Docker.
* **Actively maintained** – frequent updates from the Upstash team.
* **Rich toolset** – database access, web-search, text utilities, and more.
* **Open source** – released under the MIT licence.

---

## Installing Context7 in Roo Code

There are two common ways to register the server:

1. **Global configuration** – available in every workspace.
2. **Project-level configuration** – checked into version control alongside your code.

We'll cover both below.

### 1. Global configuration

1. Open the Roo Code **MCP settings** panel by clicking the <Codicon name="server" /> icon.
2. Click **Edit Global MCP**.
3. Paste the JSON below inside the `mcpServers` object and save.

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

**Windows (cmd.exe) variant**

```json
{
  "mcpServers": {
    "context7": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

Also on **Windows (cmd)** you may need to invoke `npx` through `cmd.exe`:

<img src="/img/recommended-mcp-servers/context7-global-setup-fixed.png" alt="Adding Context7 to the global MCP settings" width="600" />

### 2. Project-level configuration

If you prefer to commit the configuration to your repository, create a file called `.roo/mcp.json` at the project root and add the same snippet:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

**Windows (cmd.exe) variant**

```json
{
  "mcpServers": {
    "context7": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

<img src="/img/recommended-mcp-servers/context7-project-setup-fixed.png" alt="Adding Context7 to a project-level MCP file" width="600" />

> When both global and project files define a server with the same name, **the project configuration wins**.

---

## Verifying the installation

1. Make sure **Enable MCP Servers** is turned on in the MCP settings panel.
2. You should now see **Context7** listed. Click the <Codicon name="activate" /> toggle to start it if it isn't already running.
3. Roo Code will prompt you the first time a Context7 tool is invoked. Approve the request to continue.

<img src="/img/recommended-mcp-servers/context7-running-fixed.png" alt="Context7 running in Roo Code" width="400" />

---

---

## ClickHouse Loom

[ClickHouse Loom](https://github.com/ClickHouse/loom) is an open-source (Apache-2.0), self-hosted context plane for coding agents. It keeps persistent memory, a code index, document search, decision records, and run history on one server, links lessons directly to indexed code symbols, and flags stale memories automatically when that code changes.

### Why we recommend ClickHouse Loom

* **Code-linked memory**: Memories that reference functions or files track refactors and get flagged automatically when the underlying code changes.
* **Shared across clients**: Connect Roo Code, Claude Code, Codex, and Cursor to the same server and namespace so decisions carry across tools and teammates.
* **Flexible deployment**: Run locally with no Docker via Loom Lite (embedded chDB and embedded Keeper), or self-host for a team with Docker or Kubernetes.
* **Open source**: Released under the Apache-2.0 license with full documentation at [loom.clickhouse.com](https://loom.clickhouse.com/docs).

### Installing ClickHouse Loom in Roo Code

Start a local Loom server (default endpoint `http://localhost:7777/mcp` in single-user mode, no auth token required), then add it to your global MCP settings or `.roo/mcp.json`:

```json
{
  "mcpServers": {
    "loom": {
      "type": "streamable-http",
      "url": "http://localhost:7777/mcp"
    }
  }
}
```

For a shared team server with authentication enabled, add an `Authorization` header:

```json
{
  "mcpServers": {
    "loom": {
      "type": "streamable-http",
      "url": "https://loom.example.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_LOOM_API_KEY"
      }
    }
  }
}
```

## Next steps

* Browse the list of tools shipped with Context7 in the server pane.
* Configure **Always allow** for the tools you use most to streamline your workflow.
* Want to expose your own APIs? Check out the [MCP server creation guide](/features/mcp/using-mcp-in-roo#enabling-or-disabling-mcp-server-creation).

Looking for other servers? Watch this page – we'll add more recommendations soon! 