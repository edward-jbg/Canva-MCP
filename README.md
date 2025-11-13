# Canva MCP Configuration

This repository contains MCP (Model Context Protocol) server configurations.

## Configured Servers

### Zapier
- **Command**: `npx mcp-remote`
- **Endpoint**: `https://actions.zapier.com/mcp/sk-ak-EXZ18H9vot4f3YrQgajNYdFlYi/sse`
- **Purpose**: Connects to Zapier actions via MCP

## Usage

To use this configuration with Claude Desktop or Claude Code, copy the contents of `mcp.json` to your Claude configuration file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

## Configuration File

See [mcp.json](./mcp.json) for the complete configuration.
