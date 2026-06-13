---
name: lean-browse
description: Drive a browser or read the web with minimal context cost — default to text-based accessibility/DOM snapshots instead of screenshots, auto-detect the lightest available driver (plain HTTP fetch → text-first browser MCP → text-first CLI → screenshot driver as last resort), interact via element refs instead of pixel coordinates or vision, and keep context lean (no stale snapshots, no full-tree re-dumps, large output saved to disk and read on demand). Use when the agent needs to browse, navigate, scrape, fill forms, or automate/test a web app and you want to avoid burning context on screenshots and bloated page dumps — or when an agent's browser usage is filling the context window too fast.
---

# Lean Browse — Text-First, Low-Context Browsing

Drive the browser using the cheapest representation that still gets the job done. The core waste you are avoiding: **screenshots** (each image costs thousands of tokens) and **stale page snapshots** that keep riding along in context after you've already left the page. A text accessibility snapshot is roughly 2–5 KB versus ~500 KB–2 MB for a screenshot and handles the large majority of browsing — so vision is a last resort, not the default.

Two distinct sources of bloat, both must be controlled:

1. **Image cost** — screenshots are huge; take one only when text genuinely cannot answer the question.
2. **Snapshot accumulation** — even cheap text snapshots bloat context if you re-dump full page trees and never let old ones fall away. Treat page state as disposable.

For the full cost model, driver-specific setup (how to keep Playwright MCP in accessibility mode, etc.), the screenshot-justification checklist, the context-hygiene playbook, and good-vs-bad examples, read `reference.md` in this skill folder.

## Operating principles

- **Text-first, screenshot-last.** Default to the accessibility/DOM-text snapshot for both reading and acting on a page. Reach for a screenshot only when justified (see Step 4).
- **Interact via refs, not vision.** Use element refs from the snapshot (e.g. `e5`, `@e1`) to click/type/select. Never guess pixel coordinates or rely on "seeing" the page to act.
- **One snapshot per state, not per action.** Read after a meaningful state change, not after every click or keystroke. Batch actions between reads.
- **No stale snapshots.** The latest page state supersedes earlier ones — don't carry forward trees from pages you've already left. Don't re-dump a full tree when a scoped region or a diff will do.
- **Park big data on disk.** Full HTML, long trees, downloads, raw responses → save to a file and read back only the slice you need, instead of streaming it all into context.
- **Budget explicitly.** Cap screenshots per session and prefer text assertions over visual ones. If you're about to take a third screenshot of the same page, stop and reconsider.
- **Don't fake it.** If you can't actually drive a browser, say so — never invent page content, snapshots, or screenshot results.

## Step 1 — Pick the leanest available driver (auto-detect)

Detect what's available and choose the lightest path that can do the job. State your choice at the top of your work.

1. **Static / no-JS content** (reading an article, doc, JSON/API response)? Skip the browser entirely — use an HTTP fetch + readable-text extraction. Lightest possible; no driver needed.
2. **Browser MCP connected** (e.g. Playwright MCP)? Use it in **accessibility-snapshot mode**, not vision. Prefer its snapshot/aria tools; avoid its screenshot tools unless Step 4 applies. If a `--vision` / screenshot mode is on by default, disable it or simply don't call those tools.
3. **A text-first browser CLI available** (e.g. `agent-browser`, Playwright CLI)? Good option — these return compact text + refs and/or save snapshots to disk, so you read only what you need rather than streaming everything into context.
4. **Only a screenshot/vision-heavy driver available?** Use it, but apply every screenshot-minimization rule below, and tell the user that a lighter setup (a text-first browser MCP or CLI) would cut context use dramatically.

Need JavaScript/interactivity → tiers 2–4. Just reading text → tier 1. Always prefer the lowest viable tier.

## Step 2 — Read the page the cheap way

- Pull **one** accessibility/DOM-text snapshot for the current state. Work from roles + accessible names + refs.
- **Scope it** to the relevant region/container when the tool allows; avoid full-tree dumps on content-heavy pages.
- For pure reading (articles, docs, search results), extract the **main text** (reader-mode style) rather than the entire DOM with nav, ads, and footer.

## Step 3 — Interact precisely

- Act on elements by **ref** from the snapshot — click, type, select, check.
- Re-snapshot **only** if the state actually changed and you need the new state, and request a **scoped/diff** view rather than a fresh full dump.
- Don't snapshot after every micro-action — perform a short sequence of actions, then read once.

## Step 4 — When (and how) to screenshot

Screenshot only when text can't answer the question, specifically:

- A **visual / layout / CSS** problem you must actually see, an element **not exposed in the accessibility tree** (canvas, some custom widgets), a **visual verification** the user explicitly asked for, or debugging a rendering bug.

When you do:

- **Scope to the element/region**, not the full page; **downscale** if the tool allows.
- Read it **once**, describe what matters in a sentence or two of text, then rely on that text. Don't re-feed the same image into context repeatedly.

## Step 5 — Keep context lean throughout

- Treat snapshots and screenshots as **disposable**: once you've extracted what you need, summarize it into compact notes and let the raw data fall out of context.
- Save large or reusable outputs to **disk**, reference them by path, and re-read only the narrow slice you need.
- Prune as you go: if old page state is still riding along in context and is no longer needed, stop quoting or re-including it.

## Notes

- This skill governs *how* to browse, not *what* to do on the page. It composes with task skills — e.g. a playtest, scrape, or research task should adopt these rules to stay context-cheap.
- If the user explicitly wants pixel-level visual QA, screenshots are legitimate — just keep them scoped, downscaled, and not re-analyzed in a loop.
- State the driver/tier you used and anything you couldn't do; distinguish "couldn't read it cheaply" from "the page is broken."
