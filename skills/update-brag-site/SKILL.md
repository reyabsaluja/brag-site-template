---
name: update-brag-site
description: "Refresh a brag site: harvest the requester's real work across GitHub, Slack, Google Docs, Fellow/Meet, and Vault, then rewrite the square data arrays in index.html and open a PR. Use when someone asks to refresh or update their brag site, or @-mentions you pointing at a brag-site repo and this skill."
---

# Update a brag site

A **brag site** is a single `index.html` where every square is ONE real contribution of
the owner's, colored by which body of work it belongs to, linking straight to the actual
PR / doc / thread instead of describing it. This skill refreshes that site: you harvest the
owner's real footprint across every tool you can reach, rewrite the data arrays in
`index.html`, and **open a PR** for them to review.

You are the researcher; the owner is the fact-checker. **Nothing on the site is invented —
every square must open something real.** If you can't link a thing, it doesn't go on.

## Inputs

You'll typically be handed a repo (e.g. `shopify-playground/brag-site-template`) and, often,
a Slack @-mention asking you to run this skill. If the repo isn't obvious, ask. The owner is
whoever you're doing this *for* — usually the person who triggered you (see step 1).

## Workflow

### 1. Confirm who the site is for — don't guess
Use the tools you have to establish identity, and confirm it from the tools rather than
assuming:
- Slack: who am I / who mentioned me.
- GitHub: the authenticated user (and the account whose work you're cataloging).
- Vault / HR: current user's name, team, manager/mentor, current role and term.

Get their name, handles (GitHub + Slack), team, and manager. These anchor authorship checks
and the identity block at the top of the page.

### 2. Harvest contributions from EVERY source you can reach
Cover the owner's current role/term. Cast wide, then keep only what's real and linkable:
- **GitHub** — PRs they authored (merged and open) and reviews they gave, across every org/repo they work in. A PR they *reviewed* is a review, not something they shipped.
- **Slack** — threads they started or meaningfully drove: decisions, proposals, debugging, help they gave.
- **Google Docs** — design docs, proposals, writeups they authored or co-authored.
- **Meetings** (Fellow / Meet / calendar notes) — 1:1s, pairings, design reviews worth remembering: who they worked with and on what.
- **Vault / wiki** — posts they wrote, projects they championed or contributed to.
- Anything else genuinely theirs.

### 3. Turn each real item into one square object
Each square is one object. The data model (see the repo's `README.md` for the canonical table):

| field   | what it is |
|---------|------------|
| `id`    | short unique string (used internally) |
| `t`     | title, shown bold on hover |
| `m`     | meta line, e.g. `"my-repo · Jun 12"` or `"#team-chan · review"` |
| `proj`  | color group — 3–4 bodies of work → `projectA` / `projectB` / `projectC`, `misc` for one-offs |
| `heat`  | `1`, `2`, or `3` — how much it mattered (`3` = headline work) |
| `desc`  | one or two honest sentences on what it was and why it mattered (optional) |
| `url`   | a link that opens the REAL thing — a PR, doc, or thread (optional but strongly preferred) |
| `video` | path to an `.mp4` under `assets/` — makes the square playable (optional) |

- Group the work into 3–4 `proj` bodies of work and **rename the CSS color-group comments to match** (they live in the `<style>` block).
- Pick the owner's single biggest thing and make it the **`FLAGSHIP`** object (the one headline square).

### 4. Rules — do not break these
- **Nothing invented.** If you can't link it, don't add it.
- **Verify authorship.** A review is a review, not something they shipped.
- **Only what they'd be comfortable sharing** on an internally-reachable page — a Quick site is reachable by anyone internal with the link.
- **Leave the engine untouched.** Only replace the *contents* of the data arrays
  (`SHIPPED` / `BUILT` / `DOCS` / `FLAGSHIP` / `DISCUSSIONS` / `MEETINGS` / `EXPERIMENTS` /
  `REVIEWS`) and the identity block at the top (name, role, link chips, page mark). Do not
  touch the layout, hover cards, ripple, drag, remove/restore, or video-modal code below the
  data.
- **Removing is a viewer control, not an edit you make.** The page's corner **×** hides a
  square (a reversible, browser-remembered hide via the `bragsite:hidden` localStorage key)
  and the **Restore** button brings hidden squares back — that's for the *owner* to tailor
  their view. When you refresh the site you add/replace/drop *square objects* in the data
  arrays; you don't touch the hide layer. To retire a contribution for good, delete its
  object from the array (not by pre-hiding it).
- **Optionally, bake an impact ranking.** The page has a "Reorder by impact" button. You
  *may* set the `IMPACT_ORDER` array (a data-level const marked `EDIT:`, just below the
  squares) to a curated list of square `id`s, most-important-first — headline work at the
  front — so that button reflects your judgment. It's still just data, so this doesn't
  break the "leave the engine untouched" rule. Leave it `null` to keep the automatic
  flagship-then-`heat` default. Every `id` you list must exist and be spelled exactly.

### 5. Sanity-check the file
- The `<script>` must still parse — no syntax errors.
- No duplicate `id`s.
- Every square that has a `url` points at something that actually opens.

### 6. Open a PR — do not merge
Check out the named repo, make the edits on a branch, and open a pull request. **Do not
merge it** — the owner reviews and merges. In the PR description, tell them:
- how many squares you added and **from which sources**,
- which items you were **unsure about** (flag them rather than guessing — leave them out or call them out),
- anything that needs their judgment (grouping, the flagship pick, borderline shareability).

If you were triggered from Slack, reply in-thread with the PR link and a one-line summary.

## The one rule that matters

Every square opens something real. You research; the owner verifies. If it can't be linked,
it doesn't go on the site.
