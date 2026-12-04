# Kymoscope plugin

Lets Claude connect your data to [Kymoscope](https://kymoscope.com): tell it where your data is, for example "Connect
our OPC UA server at 192.168.1.20 to Kymoscope". It finds the right connector, tests it against your system, sends a
first sample and keeps the Kymoscope collector running as a service. No programming.

## What it runs

- The Kymoscope MCP server, [`kymoscope-mcp`](https://pypi.org/project/kymoscope-mcp/) from PyPI, pinned to an exact
  version and started with `uvx` on your computer. It needs [uv](https://docs.astral.sh/uv/).
- A skill that tells Claude the order of the steps.

## What it sends, and where

- Your measurements go from the collector on your computer to Kymoscope, end-to-end encrypted. They never pass through
  this plugin or your AI provider.
- The server contacts Kymoscope (`api.kymoscope.com`) only with your API key, to check your account and connect the
  data you choose. It also checks that the hosts you name are reachable. No telemetry.
- Your API key is created in your browser after you click Allow, and reaches your computer sealed so only it can open
  it. It never shows in the chat.

## What it asks you

Every change shows a preview first and waits for your yes. Steps that need administrator rights ask through your
system's own prompt (Windows' "Do you want to allow…", or your password on Linux and macOS); if you decline, you get
the exact commands to run yourself or send to IT.

## Where it works

Claude Code and Cowork on your computer. In Claude Desktop's chat, install the extension from
[kymoscope.com/mcp](https://kymoscope.com/mcp) instead.

## Docs and support

Full documentation, including notes for your IT and security team: https://kymoscope.com/docs/mcp.
Privacy policy: https://kymoscope.com/privacy. Support: soporte@kymoscope.com.

The plugin's files are MIT-licensed. The `kymoscope-mcp` package it installs has
[its own license](https://pypi.org/project/kymoscope-mcp/).
