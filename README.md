# The Repository — a brag site template

A brag doc is a flat list, where a two-week project reads the same size as a
one-line comment. A **brag site** shows the *shape* of your work instead: every
square is one real contribution, colored by which project it belongs to, and it
links straight to the actual PR, doc, or thread rather than describing it.

This repo is a blank version of that site. Fork it, drop in your own work, and
the layout builds itself.

![squares fill the upper half of a dome, colored by project](assets/preview.png)
<sub>(add your own screenshot at `assets/preview.png`, or delete this line)</sub>

## Quick start

1. Open `index.html` in a browser to see it running. There is no build step and
   no dependencies — it is one self-contained HTML file.
2. Edit the three things marked `EDIT:` in the file:
   - **Identity** — the `<title>`, your name, role, and the link chips.
   - **Color groups** (in the `<style>` block) — rename `projectA / projectB /
     projectC / misc / flagship` to your own projects and recolor to taste.
   - **Your contributions** (in the `<script>` near the bottom) — replace the
     example squares with real work.
3. Refresh. That's it.

## Let an agent fill it in for you

You don't have to file every square by hand. There's a **↻ Refresh** button in
the top-right of the page. When the site is deployed on
[Quick](https://quick.shopify.io), Refresh posts a message to a Slack channel that
@-mentions **river** and asks it to run the published `update-brag-site` skill:
river reads your footprint across GitHub, Slack, Google Docs, Meet/Fellow, and your
wiki, rewrites the squares in `index.html`, and **opens a PR** for you to review.
You click once; you review and merge the PR.

Set where it posts in the `REFRESH` block near the bottom of `index.html` (friendly
names — the page resolves them to Slack IDs at click-time):

```js
const REFRESH = {
  channel: "#brag-site-refresh",        // Slack channel to post into
  river:   "@river",                     // the agent to @-mention
  repo:    "your-org/your-brag-site",    // ← YOUR fork; river opens the PR here
  skill:   "update-brag-site",           // published skill river runs
};
```

`repo` is **your fork** — river opens its PR there, not against the template. Set it
before you deploy, or the button will point river at the wrong repo.

The page can't harvest anything itself — a browser has no access to your accounts.
On Quick it posts to Slack *as you* via a per-user OAuth popup (no keys live in the
file); river does the harvesting and you're the fact-checker. Opened as a plain file
(no Quick), Refresh falls back to handing you the prompt to paste into river — or any
agent signed into your accounts — yourself.

river must be a skill-aware Slack agent, invited to your channel, that can run
`skills get update-brag-site` (`skills info update-brag-site` to inspect it first).
Full details in [`HARVEST.md`](HARVEST.md).

## The data model

Each square is one object. Fill the arrays in the `<script>` with your own:

| field   | what it is |
|---------|------------|
| `id`    | unique string, any value (used internally) |
| `t`     | title, shown bold on hover |
| `m`     | meta line, e.g. `"my-repo · Jun 12"` or `"#team-chan · review"` |
| `proj`  | color group: `projectA` \| `projectB` \| `projectC` \| `misc` |
| `heat`  | `1`, `2`, or `3` — how much it mattered (sets the color depth) |
| `desc`  | a sentence or two shown on hover (optional) |
| `url`   | where a click opens: a PR, doc, thread (optional) |
| `video` | path to an `.mp4` — makes the square playable in a modal (optional) |

**Color is the body of work; the deeper the square, the more it mattered.** Hue
comes from `proj`, lightness from `heat`. The `flagship` object is the single
headline square (deepest color, drawn near the apex, ignores `heat`).

The arrays (`SHIPPED`, `BUILT`, `DOCS`, `DISCUSSIONS`, `MEETINGS`,
`EXPERIMENTS`, `REVIEWS`) are just categories to keep things organized. Rename,
add, or delete them freely — only the `SQUARES` list at the bottom decides what
actually renders.

### Videos

Set `video: "assets/your-demo.mp4"` on a square and it becomes playable: hover
previews it inline, click opens it full screen. Drop the file in `assets/`.

## Reordering

The squares aren't fixed in place. Two ways to reorder them, both live-animated:

- **Drag** any square — the rest slide out of the way and it snaps into its new slot.
- **✦ Reorder by impact** (top-right) flies every square into an importance ranking:
  the flagship first, then by `heat`. Hit **Reset** to return to the default order.

Your chosen order is remembered locally (in the browser), so it survives a reload. A
plain click still opens the PR / doc / video — a drag only kicks in past a few pixels.

By default the impact button ranks automatically from your data. To hand-pick the
order instead, set the `IMPACT_ORDER` array (marked `EDIT:` in the script) to your
square `id`s, most-important-first — or let river bake one when it refreshes the site.

## Removing (hiding) a square

Hover a square and a small **×** appears in its corner — click it to drop that
contribution from the dome. This is a **reversible hide**, not a delete: the square
is only curated out of view, remembered locally in the browser, and nothing in your
data is changed. A **↩ Restore** button appears top-left of the controls whenever
anything is hidden; click it to bring every hidden square back to exactly where it
sat. It's for tailoring the view (a cleaner cut for a specific audience), not for
editing the record — to remove a contribution for good, delete its object from the
data array.

## Deploying

It is a static file, so any static host works: GitHub Pages, Netlify, an S3
bucket, or (if you're at Shopify) Quick. Nothing needs a server.

## One honest rule

Every square should open something real. The whole point is that nothing on it
is a summary you can't back up. And if you host it somewhere internally
reachable, put nothing on it you wouldn't say out loud.

## Credit

The idea of letting an agent keep and link your notes so a record maintains
itself comes from Andrej Karpathy's
[LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
This is that, pointed at your own work.
