# claude-skill-linkedin-post-engagement

A [Claude and agent skill](https://agentskills.io/specification) that analyzes LinkedIn post engagement, powered by the [LinkedIn Posts API](https://apify.com/johnvc/linkedin-posts-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Collect a profile's posts (or a set of post URLs), then measure reactions, comments, and shares against author reach to rank what performs and compute an engagement rate. Uses the Actor's built-in engagement view, so reach and reactions line up per post.

## Install

```bash
npx skills add johnisanerd/claude-skill-linkedin-post-engagement
```

The skill lives in the `apify-linkedin-post-engagement/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [LinkedIn Posts API](https://apify.com/johnvc/linkedin-posts-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per post, MCP-ready)
- Companion skill: [claude-skill-linkedin-posts-scraper](https://github.com/johnisanerd/claude-skill-linkedin-posts-scraper)
