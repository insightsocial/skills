# InsightSocial for Claude

Public data from 106 platforms inside Claude: TikTok, LinkedIn, X/Twitter, YouTube, Reddit and other
social networks, plus reviews, shops, travel, job boards, developer sites and finance. Ask for profiles,
posts, comments, followers, search results, ads or transcripts, and Claude finds the right endpoint,
tells you what a larger call costs, and returns structured data.

## What is in the plugin

- One skill, `insightsocial`, which teaches Claude the workflow: find an endpoint, price it, call it,
  page it, and read a saved result again for free.
- One remote MCP server, `https://api.insightsocial.app/mcp`.

The plugin runs no code on your computer. It has no hooks, no scripts and no package downloads.

## Install

```
/plugin install insightsocial --marketplace insightsocial/skills
```

## Sign in

Claude asks you to sign in to your InsightSocial account in the browser (OAuth) the first time it uses
the plugin. You do not need to create, copy or store anything else. Every new account gets 10 free calls.

## Try it

- "Find 20 fitness creators on TikTok with over 50k followers."
- "What are people saying under this YouTube video?"
- "Which ads is this company running on LinkedIn?"

## Cost and data

Searching for endpoints, checking prices and reading a saved result are free. Fetching data spends credits
from your InsightSocial balance; failed calls are free. Tool calls go only to the InsightSocial server,
which keeps each full result for 3 days so it can be read again for free, and a log of each call (endpoint,
inputs, credits charged) for billing and support. See the
[privacy policy](https://www.insightsocial.app/privacy-policy).

## Help

[Documentation](https://www.insightsocial.app/docs) and support@insightsocial.app.
