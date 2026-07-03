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
the top-right of the page: it hands you a ready-to-paste prompt for an agent
(e.g. Claude Code with the tool-gateway MCP). The agent reads your footprint
across Slack, Google Docs, Meet, GitHub, and your wiki, then rewrites the squares
in `index.html`. You review the diff and commit.

The page can't do this itself — a browser has no access to your accounts. The
agent does the harvesting; you're the fact-checker. Full instructions and the
prompt are in [`HARVEST.md`](HARVEST.md).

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
