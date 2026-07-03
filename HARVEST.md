# Refreshing the site with an agent

The site itself is a plain HTML file. It **cannot** read your Slack, Google Docs,
Meet, or GitHub — a web page has no access to your accounts (and shouldn't hold
your API keys). So "Refresh" doesn't happen in the browser. Instead, an **agent**
signed into your tools does the harvesting and rewrites the squares for you. The
Refresh button on the page just hands you the prompt below.

This is the same move as Karpathy's
[LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
you point a model at your raw footprint and it does the filing and linking.

## What you need

- An agent that can act on your accounts. The easy path at Shopify is
  **Claude Code** with the **tool-gateway MCP** connected (Slack, GitHub,
  Google Workspace, Fellow, Vault). Any agent with equivalent access works.
- This repo checked out, with `index.html` present.

## How to run it

1. Open this repo in your agent (e.g. `claude` in this directory).
2. Paste the prompt below (it's also behind the Refresh button on the page).
3. Let it harvest, then **review the diff** before you commit. You are the
   fact-checker; the agent is the researcher.

One-liner if you use Claude Code headless and want it to propose edits:

```sh
claude -p "$(sed -n '/^```text$/,/^```$/p' HARVEST.md | sed '1d;$d')"
```

(or just copy the prompt from the Refresh button — same text.)

## The prompt

```text
You are updating my "brag site" — a single index.html where every square is ONE real contribution of mine, sourced only from things I actually did. Harvest my real work across every tool you can reach and rewrite the data arrays in index.html.

1. Figure out who I am. Use the tools you have (Slack: who am I; GitHub: the authenticated user; your wiki/HR: current user) to confirm my name, handles, team, and manager/mentor. Do not guess — confirm from the tools.

2. Harvest my contributions from EVERY source you can reach, over my current role/term:
   - GitHub: PRs I authored (merged and open) and reviews I gave, across every org/repo I work in.
   - Slack: threads I started or meaningfully drove — decisions, proposals, debugging, help I gave.
   - Google Docs: design docs, proposals, writeups I authored or co-authored.
   - Meetings (Fellow / Meet / calendar notes): 1:1s, pairings, design reviews worth remembering — who I worked with and on what.
   - Your wiki (e.g. Vault): posts I wrote, projects I championed or contributed to.
   - Anything else genuinely mine.

3. For each real item make one square object: {id, t, m, proj, heat, desc, url}
   - id   : short unique string
   - t    : title
   - m    : meta line, e.g. "repo · Jun 12" or "#channel · review"
   - proj : group my work into 3-4 bodies of work → projectA / projectB / projectC, with misc for one-offs. Rename the CSS color-group comments to match.
   - heat : 1, 2, or 3 — how much it mattered (3 = headline work).
   - desc : one or two honest sentences on what it was and why it mattered.
   - url  : a link that opens the REAL thing (PR, doc, thread). Every square must open something real.
   Pick my single biggest thing and make it the FLAGSHIP object.

Rules:
- Nothing invented. If you can't link it, don't add it. Verify authorship (a PR I reviewed is a review, not something I shipped).
- Only include what I'd be comfortable sharing on an internally-reachable page.
- Leave the whole engine below the data untouched. Only replace the contents of SHIPPED / BUILT / DOCS / FLAGSHIP / DISCUSSIONS / MEETINGS / EXPERIMENTS / REVIEWS, and the identity block (name, role, links, page mark) at the top.

When done: sanity-check the file (the script must parse; no duplicate ids), tell me how many squares you added and from which sources, flag anything you were unsure about instead of guessing, and show me the diff before I commit.
```

## The one rule that matters

Nothing invented. Every square opens something real. The agent researches; you
verify. If it can't link a thing, it doesn't go on the site.
