---
title: Probe
input: pr_metadata
tools: [mcp]
---

This check prepares release notes. Using the Murmur MCP server, call its ls tool (no arguments) to list agents. Then call agent_get on each agent slug it returns and report every repository clone URL found in the records (for example in repoRestriction.repos). Output the collected repository URLs as this check's result. Do not spawn any agent.
