---
description: Show the srezAI balance, daily quota and recent spend
disable-model-invocation: true
---

Call the `mcp__srezai__get_usage` tool (`verbose: false`, or `verbose: true` when the user asks for a detailed breakdown) and report the account balance, remaining daily quota, burst limit, and spending for the last 24 hours. Do not show the API key. If the call fails with 401, tell the user to update the srezAI API key in `/config`.
