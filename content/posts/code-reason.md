---
title: "code-reason: program analysis for coding agents"
date: 2026-11-29
draft: true
tags: ["program analysis", "security tooling", "MCP"]
summary: "An open-source MCP server that lets coding agents query code graphs for data flow, calls, and taint paths."
---

Coding agents can read source files, but questions about how data moves through a program often need more than a text search. A call may cross files, and the path from an input to a sensitive operation may involve several functions. [code-reason](https://github.com/ph0smet/code-reason) gives an agent program-analysis tools to investigate those questions against a Code Property Graph.

The project is an open-source MCP server built on [Fraunhofer AISEC's Code Property Graph](https://github.com/Fraunhofer-AISEC/cpg). An agent can analyze a project once, then ask for entry points, callers and callees, data-flow reachability, and source-to-sink taint paths. The graph provides locations and paths the agent can inspect when forming a conclusion.

The current setup supports Java and Python. The project is still early, and a graph result is evidence for a review rather than a substitute for one. The [repository](https://github.com/ph0smet/code-reason) has setup instructions and the current tool list.
