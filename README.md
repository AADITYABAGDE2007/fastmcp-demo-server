# FastMCP Expense Tracker

A demo MCP server built with FastMCP. It provides tools to add expenses, list expenses over a date range, and summarize spending by category. It also publishes a category resource.

## Run

Install [uv](https://docs.astral.sh/uv/), then start the server with:

```bash
uv run fastmcp-demo-server
```

The SQLite database is created locally when the server starts and is ignored by Git. Expense entries stay on the machine running the server.
