# Lean Browse — Full Methodology & Reference

The full playbook behind `SKILL.md`. Read this when you need the cost model, driver-specific setup, the screenshot-justification checklist, the context-hygiene playbook, and the good-vs-bad examples. The one rule everything else serves: **use the cheapest representation of the page that still answers the question, and let it fall out of context as soon as you're done with it.**

## 1. Why this matters — the token economics

Browsing is the single easiest way to blow up an agent's context window, for two independent reasons:

1. **Image cost.** A screenshot is sent to the model as image tokens. A single full-page screenshot is on the order of ~500 KB–2 MB of data and costs thousands of tokens; a text accessibility snapshot of the same page is ~2–5 KB and a few hundred tokens. Same information value for most tasks, ~10–100× the cost.
2. **Snapshot accumulation.** Even cheap text snapshots bloat context if you keep them. A browser driver that re-streams the full accessibility tree after every navigation will, over a dozen steps, leave tens of thousands of tokens of *stale* page state in the conversation — trees for pages you already left. Documented real-world gap: ~114K tokens for an MCP run that streamed full trees vs ~27K for a CLI approach that saved snapshots to disk and read only what was needed.

So there are two levers, and this skill pulls both: **prefer text over images**, and **don't retain page state you no longer need**.

## 2. The browsing cost model (cheapest → most expensive)

Rank every way you can "look at" a page from cheap to expensive. Always use the highest item on this list that can answer the current question:

1. **Extracted main text** (reader-mode: title + body, no nav/ads/footer) — cheapest.
2. **Scoped accessibility snapshot** — one region/landmark/container, with refs.
3. **Full accessibility / ARIA tree** — roles + names + states + refs for the whole page.
4. **Raw DOM HTML** — verbose and noisy; rarely the right choice for an agent.
5. **Downscaled, element-scoped screenshot** — one widget, reduced resolution.
6. **Full-page, full-resolution screenshot** — most expensive; almost never necessary.

If you find yourself reaching for items 4–6, first ask: "Can something higher on this list answer me?" Usually yes.

## 3. Driver selection (the tiers, in detail)

Auto-detect what's available and pick the **lowest viable tier**. State the chosen driver/tier at the top of your work.

### Tier 1 — No browser: HTTP fetch + text extraction

- **Use when:** content is static or server-rendered — articles, docs, blog posts, JSON/REST responses, RSS, sitemaps, raw files. No login wall, no client-side rendering needed.
- **How:** fetch the URL and extract readable text (reader-mode / readability-style extraction, or parse the JSON directly). No browser process at all.
- **Limits:** can't run JavaScript, can't drive an SPA behind auth, can't click. If the page is empty without JS, go up a tier.

### Tier 2 — Text-first browser MCP (e.g. Playwright MCP)

- **Use when:** you need JavaScript/interaction (SPA, login, dynamic content) **and** a browser MCP server is connected.
- **Keep it lean:**
  - Use the **accessibility-snapshot** tools (they return a structured text tree with refs). These are the default for Playwright MCP — vision/screenshot tools are opt-in.
  - **Do not enable vision mode** (`--vision` / extra screenshot capabilities). If it's on, turn it off; if you can't, simply don't call the screenshot/coordinate tools except under Step 6.
  - Act via the refs the snapshot gives you (e.g. `e5`), never by coordinates.
- **Why it's good:** structured, deterministic (same element → same role+name+ref), token-cheap, no vision model required.

### Tier 3 — Text-first browser CLI (e.g. `agent-browser`, Playwright CLI)

- **Use when:** you want maximum token efficiency, or the MCP path tends to over-stream.
- **How:** these tools return compact output (a list of refs like `@e1`, a few hundred tokens) and/or **save full snapshots to disk** so the agent reads only the slice it needs. As shell commands there's also no per-call tool-schema overhead.
- **Why it's good:** this is the save-to-disk model that turns the 114K-token problem into the 27K-token one.

### Tier 4 — Screenshot/vision driver (last resort)

- **Use when:** nothing above is available, or the thing you need is genuinely not in the accessibility tree (canvas, a map widget, a pixel-level visual bug).
- **How:** use it, but apply **every** rule in Step 6, and tell the user that adding a text-first browser MCP or CLI would cut context use dramatically.

### Quick decision flow

```
Need to run JS / click / log in?
├─ No  → Tier 1 (fetch + extract text)
└─ Yes → Browser MCP connected?
         ├─ Yes → Tier 2 (a11y snapshot mode, vision OFF)
         └─ No  → Text-first CLI available?
                  ├─ Yes → Tier 3 (refs + save-to-disk)
                  └─ No  → Tier 4 (screenshot driver, minimized + warn user)
```

## 4. Reading a page cheaply

- **One snapshot per state.** Read after a meaningful change, not after every action.
- **Scope to the region** that matters (a landmark, a results list, a form) when the tool supports it. Don't dump the whole tree of a content-heavy page to find one button.
- **Reader-mode for content.** When you only need to *read* (an article, docs, search results), extract the main text, not the full DOM with chrome, nav, ads, and footer.
- **Pagination / infinite scroll:** process one page/batch, summarize what you learned into a compact note, **then** load the next — don't accumulate every batch's raw snapshot in context.
- **Tables / lists:** pull the structured text (rows/cells, or the list items + refs), not the surrounding markup.

## 5. Interacting precisely

- **Refs, not coordinates.** Click/type/select/check by the ref from the latest snapshot.
- **Batch between reads.** Do a short sequence (fill all fields → submit) and read once, instead of snapshotting between each keystroke.
- **Wait on state, not the clock.** Wait for a selector/role/network-idle, then read — don't sleep blindly and then screenshot to "check if it worked." A scoped a11y read confirms success far more cheaply.
- **Re-read narrowly.** After an action, if you need the new state, request a scoped/diff view, not a fresh full-tree dump.

## 6. Screenshots — the justified-use checklist

Take a screenshot **only** if you can name one of these reasons:

- A **visual / layout / CSS** problem you must actually see to diagnose.
- An element **not exposed in the accessibility tree** (canvas, charts, some custom/3rd-party widgets).
- A **visual verification the user explicitly asked for** (pixel-level QA, "does this look right").
- Debugging a **rendering bug** that text can't describe.

Do **not** screenshot for any of these (use a text snapshot instead):

- "To see what's on the page" → that's what the accessibility snapshot is for.
- "To confirm my click worked" → re-read the scoped state.
- "To find a button to click" → the snapshot already lists interactive elements with refs.

When a screenshot is justified:

- **Scope to the element/region**, not the full page.
- **Downscale** if the tool allows.
- **Read it once.** Describe what matters in a sentence or two of text, then rely on that text. Never re-feed the same image into context repeatedly.
- **Cap it.** If you're about to take a third screenshot of the same page, stop — the answer probably isn't visual.

## 7. Context-hygiene playbook

The discipline that prevents slow death by accumulation:

- **Snapshots are disposable.** The latest page state supersedes all earlier ones. Don't carry forward trees from pages you've left.
- **No full re-dumps.** When you only changed part of the page, ask for the changed region or a diff — not the whole tree again.
- **Disk over context for big data.** Full HTML, long trees, downloaded files, large API responses → save to a file, reference it by path, and read back only the narrow slice you need.
- **Summarize-and-drop.** Convert raw page data into a compact note ("results 1–10 are X, pagination ref is `@e22`") and let the raw snapshot fall out of context.
- **Delegate heavy crawls.** If a task needs to traverse many pages, run it in a sub-agent (or a save-to-disk CLI) so the bulk page data never lands in the main context — return only the distilled result.
- **Watch for bloat signals:** you're re-quoting old snapshots, the same screenshot appears more than once, or you're pasting full HTML. Each is a cue to prune.

## 8. Anti-patterns → fixes

| Anti-pattern (bloats context) | Lean fix |
| --- | --- |
| Screenshot after every click | Scoped a11y snapshot after each *state change* |
| Re-dump the full ARIA tree each step | Request a scoped region / diff |
| Paste full page HTML into the conversation | Save to disk; read only the needed slice |
| Re-analyze the same screenshot repeatedly | Describe it once in text, then discard the image |
| Run the browser in vision/screenshot mode by default | Use accessibility-snapshot mode; vision off |
| `sleep(3)` then screenshot to check state | Wait for selector/role, then scoped text read |
| Load all infinite-scroll batches, then read | Read → summarize → drop → load next |
| Open a browser to read a static article | Tier 1: fetch + extract main text |

## 9. Composing with task skills

`lean-browse` governs **how** you browse; a task skill governs **what** you're trying to accomplish. They stack:

- **`user-playtest`** — still clicks every page and runs CRUD, but drives via a11y snapshots + refs and only screenshots at genuine failures (which is exactly the evidence a bug report wants). Far cheaper per page.
- **Scraping / data extraction** — Tier 1 wherever possible; otherwise Tier 3 save-to-disk so raw pages never flood context.
- **Research** — read main text, summarize per source into notes, drop the raw page.

When a task skill and this skill seem to conflict (e.g. a playtest "wants" a screenshot of every screen), default to text and apply the Step 6 checklist — screenshot only the failures and the explicit visual checks.

## 10. Self-check before finishing

- Did I default to **text** (fetch/a11y) and use the **lowest viable tier**?
- Can I **justify every screenshot** against the Step 6 list? Were they scoped, downscaled, read once?
- Is any **stale page state** still riding along in context that I should have dropped?
- Is large/raw data **on disk** rather than pasted into the conversation?
- Did I **state the driver/tier** I used, and honestly note anything I couldn't read cheaply (vs. the page being broken)?

If any answer is "no," fix it before wrapping up.
