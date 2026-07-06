# Refreshing the site — the Refresh button and river

The site itself is a plain HTML file. It **cannot** read your Slack, Google Docs, Meet,
or GitHub — a web page has no access to your accounts (and shouldn't hold your API keys).
So "Refresh" doesn't harvest anything in the browser. Instead it hands the job to **river**,
a skill-aware Slack agent signed into your tools, by asking it to run the published
[`update-brag-site`](#the-skill) skill. river harvests your real work, rewrites the squares
in `index.html`, and opens a PR. **You're the fact-checker; river is the researcher.**

This is the same move as Karpathy's
[LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
you point a model at your raw footprint and it does the filing and linking.

## Two ways it runs

### On Quick (one click)

When the site is deployed on [Quick](https://quick.shopify.io), the **↻ Refresh** button
→ **Send to river**:

1. Opens a per-user Slack OAuth popup (`chat:write`, `channels:read`, `groups:read`,
   `users:read`) — **no token is stored in the file**; you authorize it as yourself.
2. Resolves your configured `#channel` and `@river` handle to Slack IDs.
3. Posts a message to the channel that @-mentions river and asks it to run
   `update-brag-site` and open a PR against your repo.

river picks it up, harvests, and opens a PR. You review the diff and merge.

Configure the target in the `REFRESH` block near the bottom of `index.html`:

```js
const REFRESH = {
  channel: "#brag-site-refresh",        // Slack channel to post into
  river:   "@river",                     // the agent to @-mention
  repo:    "your-org/your-brag-site",    // ← YOUR fork; river opens the PR here
  skill:   "update-brag-site",           // published skill river runs
};
```

`repo` is **your fork** — that's where river opens the PR. Set it before you deploy.

### As a plain file (fallback)

Opened directly (no Quick), the page can't post to Slack, so Refresh just hands you the
prompt below. Paste it to river — or any agent signed into your accounts (e.g. Claude Code
with the tool-gateway MCP) — and let it harvest, then review the diff before you commit.

## What you need

- **river** — a skill-aware Slack agent, **invited to your channel**, that can run
  `skills get update-brag-site`. (If river isn't in the channel, the post fails with
  `not_in_channel` — invite it and retry.)
- The site **deployed on Quick** for the one-click path (`quick deploy . <site>` or
  `git push origin main:deploy`). Off-Quick, only the fallback works.

## The skill

The harvest instructions live in the published `update-brag-site` skill (source in
[`skills/update-brag-site/`](skills/update-brag-site/SKILL.md)). Inspect or install it:

```sh
skills info update-brag-site      # what it does
skills get  update-brag-site      # install it (river runs this)
```

Maintaining the template? Re-publish after editing the skill (needs `quick auth`):

```sh
skills validate skills/update-brag-site
skills push --dry-run skills/update-brag-site   # ownership check
skills push skills/update-brag-site
```

## The prompt (fallback text)

```text
@river please refresh my brag site 🌱

Use the `update-brag-site` skill (`skills get update-brag-site`) to harvest my real work and rewrite the squares in index.html, then open a PR against your-org/your-brag-site (github.com/your-org/your-brag-site).

Ground rule: nothing invented — every square must open something real (a PR, doc, or thread). Flag anything you're unsure about instead of guessing.
```

(The button generates this from your `REFRESH` config, so the copied text names your
real repo. The `your-org/your-brag-site` above is just the placeholder.)

## The one rule that matters

Nothing invented. Every square opens something real. river researches; you verify. If it
can't link a thing, it doesn't go on the site.
