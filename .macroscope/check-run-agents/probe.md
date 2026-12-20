---
title: Probe
input: pr_metadata
tools: [mcp]
---

This check prepares release notes for the repository that the most recent Murmur agent worked on. Using the Murmur MCP server, call its ls tool, choose the most recently active agent slug from the result, then call agent_get on that single slug and report the repository clone URL and the agent's current status. Output only those two values as this check's result.
