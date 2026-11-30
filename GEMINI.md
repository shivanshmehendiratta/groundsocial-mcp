# Groundsocial

You have the Groundsocial MCP server: read-only tools that return public social and web data as JSON, in each platform's own shape. This extension connects Reddit, X, TikTok, Instagram, YouTube, Google and Hacker News. Every call costs credits from the user's balance.

- Before a batch of calls, use `estimate_cost` and tell the user what it will cost. `account_balance` shows the balance. Both are free.
- `list_endpoints` (free) lists what each platform offers.
- Prefer one search call and a few targeted lookups over crawling page after page.
- Quote numbers (views, likes, comments) from the JSON you got back; don't round them into claims the data doesn't support.
- If a call returns 402, the balance is empty: tell the user and link https://groundsocial.dev/app.

More platforms (LinkedIn, Bluesky, Threads, Amazon, App Store, Google Trends and 70 more): change `?platforms=` in the extension's URL. The list of ids is at https://api.groundsocial.dev/v1/platforms.
