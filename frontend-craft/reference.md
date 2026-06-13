# Frontend Craft — Full Methodology & Reference

The full playbook behind `SKILL.md`. The one rule everything serves: **a UI should look like deliberate decisions were made — about the stack, the design direction, the tokens, and every state — not like a default template with the colors swapped.** "Slop" is the absence of those decisions.

Order matters. Detect the stack (§1) and lock the design direction (§2–3) *before* writing UI. Then tokens (§4), research (§5), build against the checklists (§6–8), and self-review (§10).

## 1. Detect the stack first

Never propose a component before you know what the project is built with. A right-looking component in the wrong framework is useless. Determine each of these and state what you found:

| Dimension | What to look for | Where |
| --- | --- | --- |
| **Framework** | React, Next.js, Vue, Nuxt, Svelte/SvelteKit, Angular, SolidJS, Astro, plain HTML | `package.json` deps, config files (`next.config`, `nuxt.config`, `svelte.config`, `angular.json`, `astro.config`), file extensions (`.tsx/.vue/.svelte`) |
| **Language** | TypeScript vs JavaScript | `tsconfig.json`, file extensions |
| **Styling system** | Tailwind, CSS Modules, styled-components/Emotion, Sass/SCSS, vanilla CSS, UnoCSS, vanilla-extract, CSS vars | deps, `tailwind.config`, `*.module.css`, `*.scss`, styled imports |
| **Component / UI library** | shadcn/ui, Radix, Headless UI, MUI, Chakra, Mantine, Ant Design, DaisyUI, Bootstrap; Vuetify, PrimeVue, Naive UI, Element Plus; SvelteUI/Skeleton; Angular Material | deps, `components/ui/*`, import statements |
| **Design tokens / theme** | existing color palette, type scale, spacing, radius, dark mode | `tailwind.config` theme, CSS custom properties (`:root { --... }`), a theme/`tokens` file |
| **Fonts & icons** | font family + loader, icon set | `next/font`, `@fontsource`, `<link>`, `lucide`/`heroicons`/`react-icons`/`@mui/icons` |
| **Conventions** | folder structure, naming, how existing components are written | scan a few existing components |

**Hard rules from detection:**

- Use only components/patterns compatible with the detected framework and styling system.
- If a UI library already exists, **build within it** — extend it, theme it, compose it. Do not add a second, competing UI kit.
- If nothing exists yet (greenfield), pick a stack-appropriate, well-maintained option and say why; prefer headless + tokens (e.g. Radix/Headless UI + Tailwind for React) over heavy all-in-one kits unless the user wants one.
- Match existing file/naming/structure conventions rather than introducing your own.

## 2. Lock the design direction

Design is a decision, not a default. Resolve the direction before building.

1. **Look for an existing source of truth:** `DESIGN.md`, a brand/style guide, a Figma link in the README, an existing theme/token config, or a clearly established look in current components. If found, **follow it** — consistency with what exists beats your personal preference.
2. **If none exists, ask the user.** Don't guess their taste. Offer a concrete menu (below) plus a few short questions, so the choice is quick and specific rather than open-ended.
3. **Persist the decision** by writing `DESIGN.md` (template in §3). This makes the direction explicit, reviewable, and reusable for future work.

### Theme menu (offer as concrete starting points)

- **Minimal / Clean** — generous whitespace, restrained palette, strong type hierarchy, few borders. (think: Linear, Vercel)
- **Professional / Corporate** — dependable, neutral, data-friendly, conservative spacing. (think: Stripe dashboard, enterprise SaaS)
- **Friendly / Playful** — warmer palette, rounder radii, lively but controlled motion. (think: Duolingo, consumer apps)
- **Editorial / Content-first** — typography-led, large readable measures, calm color. (think: Medium, docs sites)
- **Bold / Brutalist** — high contrast, heavy type, hard edges, deliberate "raw" feel.
- **Dark-first** — designed primarily for dark mode with a tuned light variant.
- **Custom** — user brings brand colors / a reference product to match.

### Short questions to pin it down

- Light, dark, or both? Which is primary?
- Brand or accent colors to honor? (hex or "match this product")
- Density: airy/spacious vs compact/data-dense?
- Personality: serious & trustworthy, modern & minimal, warm & approachable, or bold & expressive?
- Any product whose look they admire (as a reference, not to clone)?
- Audience/context (consumer app, internal tool, marketing site, dashboard)?

Keep it to a couple of choices, not an interrogation — pick sensible defaults for anything they don't care about and record them in `DESIGN.md`.


## 3. `DESIGN.md` template

When no design source of truth exists, write this after the user picks a direction. Keep it concrete — values, not adjectives — so it can actually drive implementation.

```markdown
# Design Direction

## Theme
<chosen theme + one-line intent, e.g. "Minimal/Clean — calm, type-led, generous whitespace">
Modes: <light | dark | both; which is primary>

## Stack (detected)
Framework: <e.g. Next.js + React + TypeScript>
Styling: <e.g. Tailwind CSS>
Component library: <e.g. shadcn/ui (Radix)>
Icons / Fonts: <e.g. lucide-react / Inter (next/font)>

## Color tokens
Background / Surface / Border: <values>
Foreground / Muted foreground: <values>
Primary (+ foreground): <values>
Accent / Secondary: <values>
Semantic — success / warning / danger / info: <values>
(All pairs must meet WCAG AA contrast — see §7.)

## Typography
Font family: <heading / body / mono>
Type scale: <e.g. 12 / 14 / 16 / 18 / 20 / 24 / 30 / 36 / 48>
Weights: <e.g. 400 body, 500 medium, 600 headings>
Line-height / measure: <e.g. 1.5 body; max ~70ch for prose>

## Spacing & layout
Spacing scale: <e.g. 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64>
Container widths / breakpoints: <e.g. sm 640 / md 768 / lg 1024 / xl 1280>
Density: <airy | compact>

## Shape & depth
Radius scale: <e.g. sm 4 / md 8 / lg 12 / full>
Shadow/elevation: <when and how much — restrained>

## Motion
Durations / easing: <e.g. 150–250ms, ease-out; respect prefers-reduced-motion>

## Principles & non-goals
- <e.g. "Color carries meaning, not decoration">
- <e.g. "No gradients; flat surfaces with subtle borders">
- References (inspiration, not to clone): <links/products>
```

Map these tokens into the project's **real** theming mechanism (e.g. `tailwind.config` theme + CSS variables, or a tokens file), not into scattered inline values.

## 4. Design tokens — the anti-slop foundation

Slop is usually ad-hoc values everywhere; craft is a small, consistent token system that everything references.

- **Color:** define semantic tokens (`background`, `foreground`, `muted`, `border`, `primary`, `accent`, `success/warning/danger/info`) with light/dark variants, not raw hex in components. Limit the palette; use a tonal scale (e.g. 50–900) per hue. Every text/background pair must pass contrast (§7).
- **Typography:** one type scale (a small set of sizes), defined weights and line-heights, a readable measure (~60–75ch) for prose. Don't pick font sizes at random.
- **Spacing:** a single spacing scale (e.g. multiples of 4). All margins/padding/gaps come from it — this alone removes most "off" looking layouts.
- **Radius / shadow / border:** a small radius scale and restrained elevation. Pick one approach (e.g. subtle borders *or* soft shadows) and apply it consistently.
- **Motion:** standard durations/easings; always honor `prefers-reduced-motion`.
- **Z-index / layering:** a named scale rather than arbitrary `z-9999`.

Rule of thumb: if you're typing a literal color, size, or spacing value into a component, ask whether it should be a token instead. Usually yes.


## 5. Researching components & patterns (independently, lean)

Find the right pattern instead of inventing a worse one — but stay context-cheap by following the `lean-browse` discipline (text-first, no screenshot loops, read docs as text).

**What to research:** the accessible structure of the component you need (e.g. how a proper combobox/dialog/menu handles focus and keyboard), an API that fits the detected stack, and how it themes via tokens.

**Where, by stack (use what's compatible — don't import a second kit):**

- **React / Next** — shadcn/ui, Radix Primitives, Headless UI, React Aria (Adobe) for accessible behavior; Tailwind UI / patterns for layout ideas. If MUI/Chakra/Mantine/Ant already present, use *their* components and theme APIs.
- **Vue / Nuxt** — Radix Vue / Reka UI, Headless UI Vue; or the existing kit (Vuetify, PrimeVue, Naive UI, Element Plus).
- **Svelte / SvelteKit** — Melt UI / Bits UI, Skeleton; or the existing kit.
- **Angular** — Angular CDK + Material, or Spartan/ng primitives.
- **Plain HTML / Astro** — semantic HTML + a headless layer; keep dependencies minimal.

**Rules:** confirm license and maintenance before adopting; copy the *accessible behavior and structure*, then restyle with the project's tokens (don't paste in a foreign design). Prefer headless/unstyled primitives + your tokens over heavy pre-styled kits when starting fresh, so the result doesn't look like a stock template.

## 6. Anti-slop checklist

The recognizable tells of AI-generated UI, and what to do instead. Walk this before claiming done.

| Slop tell | Craft instead |
| --- | --- |
| Unthemed default component look (stock shadcn/Bootstrap/MUI) | Apply the project's tokens; tune color, radius, spacing, type to the theme |
| Gratuitous purple/indigo gradients, reflex "glassmorphism" | Use color from the palette, purposefully; flat surfaces unless the theme calls for depth |
| Emoji used as icons/section headers | Real icon set from the stack; text headings |
| Everything centered; one column; no hierarchy | Intentional layout, alignment, and visual hierarchy; left-align body text |
| Inconsistent spacing / random sizes | Everything from the spacing & type scales |
| Drop shadows + rounded-2xl on every element | Restrained, consistent elevation and radius |
| Placeholder/lorem/“Card Title” filler | Real, contextual content and labels |
| Only the happy path rendered | All states (§8) |
| Walls of same-weight text | Hierarchy via size/weight/color/space |
| Low-contrast “aesthetic” gray-on-gray | Meet AA contrast (§7) |
| Decorative clutter with no function | Remove anything that isn't earning its place |

## 7. Accessibility checklist (not optional)

- **Semantic HTML:** real `<button>`, `<a href>`, `<nav>`, `<main>`, headings in order. Don't make a `<div>` clickable when a button fits.
- **Labels:** every input has an associated `<label>`; icon-only buttons have `aria-label`; images have meaningful `alt` (or `alt=""` if decorative).
- **Contrast:** text ≥ 4.5:1 (≥ 3:1 for large text); UI/icon boundaries ≥ 3:1. Verify the token pairs.
- **Focus:** visible focus indicator on every interactive element; logical tab order; no keyboard traps.
- **Keyboard:** all interactions operable without a mouse; menus/dialogs/comboboxes follow the expected key patterns (Esc closes, arrows move, focus is managed/trapped in modals).
- **State & motion:** don't signal state by color alone (add icon/text); respect `prefers-reduced-motion`.
- **ARIA last:** prefer native semantics; add ARIA only to fill genuine gaps, correctly.


## 8. Every-state checklist

Design the whole lifecycle of every view and component, not just the populated happy path:

- **Loading** — skeleton or spinner with layout that doesn't jump (avoid layout shift).
- **Empty** — a real empty state: what it is, why it's empty, and the next action. Not a blank box.
- **Error** — human-readable message + a way to recover/retry; never a silent failure or raw stack trace.
- **Success / confirmation** — feedback that an action worked (toast, inline confirmation, state change).
- **Partial / loading-more** — pagination/infinite-scroll and optimistic updates handled.
- **Disabled / read-only / no-permission** — clear, not just greyed with no explanation.
- **Interactive states** — hover, focus, active, selected, invalid for every control.
- **Edge content** — very long strings (truncation/wrapping), tiny and huge counts, missing images/avatars, long lists.

## 9. Good vs bad (quick illustrations)

```text
BAD  — slop
<div className="text-center p-4 rounded-2xl shadow-lg bg-gradient-to-r from-purple-500 to-pink-500">
  <h1>🚀 Welcome!</h1>
  <p>Lorem ipsum dolor sit amet.</p>
  <div onClick={go} className="cursor-pointer">Click here</div>
</div>

GOOD — intentional (tokens, semantics, hierarchy, real content)
<section className="mx-auto max-w-2xl px-6 py-12">
  <h1 className="text-3xl font-semibold tracking-tight text-foreground">
    Your projects
  </h1>
  <p className="mt-2 text-muted-foreground">
    Create a project to start tracking deployments.
  </p>
  <Button className="mt-6" onClick={createProject}>New project</Button>
</section>
```

What changed: a real semantic structure and heading; tokenized colors (`text-foreground`, `text-muted-foreground`) instead of a reflex gradient; a real `<Button>` instead of a clickable `div`; concrete copy instead of lorem and emoji; spacing from the scale; left-aligned, hierarchical layout instead of centered filler.

The same idea applies in any framework: semantic markup + tokens + real content + handled states + accessible controls — restyled to the chosen theme, not left at the library default.

## 10. Self-review before done

- **Gates:** did I detect the stack and use only compatible components? Is the design direction from `DESIGN.md` (and did I write/update it if it was missing)?
- **System:** are color/type/spacing/radius driven by tokens, with no scattered magic values?
- **Slop:** does it pass the §6 checklist — no default-template look, no gratuitous gradients/emoji, real content, clear hierarchy?
- **States:** are loading/empty/error/success/disabled and interactive states all handled (§8)?
- **A11y:** semantic HTML, labels, contrast, visible focus, keyboard operability (§7)?
- **Responsive:** does it hold up at small and large viewports?
- **Verify:** did the build/typecheck/lint pass and the UI actually render? State honestly anything you couldn't verify.

If any answer is "no," fix it before reporting done.
