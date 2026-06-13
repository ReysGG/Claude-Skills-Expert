---
name: frontend-craft
description: Build or refine frontend UI that looks intentionally designed, not generic AI slop. Detects the project's actual stack first (framework, language, styling system, existing component library, design tokens) so it never proposes a mismatched component, then locks a design direction — follows `DESIGN.md` if it exists, otherwise asks the user to pick a theme/direction and writes `DESIGN.md` to persist it. Researches components and patterns independently (text-first, lean on context) that fit both the stack and the theme, and builds with a real design-token system, all UI states, responsiveness, and accessibility. Use when the user wants to build, style, redesign, or polish a UI/page/component/screen, asks to make something "look good" or less generic/AI-generated, or wants a consistent design system.
---

# Frontend Craft — Intentional UI, Not AI Slop

Build frontend that looks like someone *decided* how it should look, rather than the generic default that every AI-generated UI converges to. "Slop" is the tell-tale sameness: unthemed default components, gratuitous purple gradients, emoji headings, everything centered, inconsistent spacing, placeholder lorem text, no empty/error states, and inaccessible markup. The antidote is intentionality: a coherent design system, components that fit the real stack, real content, and every state handled.

Two hard gates before you write any UI — do not skip them:

1. **Know the stack.** What framework, language, styling system, and component library does this project actually use? Every component choice must be compatible. Proposing a React component for a Vue app, or a second UI kit alongside an existing one, is an immediate failure.
2. **Know the design direction.** If `DESIGN.md` exists, it is the source of truth. If it doesn't, ask the user which direction/theme they want, then write `DESIGN.md` so the decision is explicit and reusable. Never silently guess the user's taste.

Read `reference.md` in this skill folder for the full methodology: the stack-detection matrix, the theme menu, the `DESIGN.md` template, the design-token spec, the anti-slop and accessibility checklists, framework-specific component sources, and good-vs-bad examples.

## Operating principles

- **Detect before you propose.** Identify framework, language (TS/JS), styling system (Tailwind/CSS-modules/CSS-in-JS/Sass/etc.), any existing UI/component library, design-token/theme config, fonts, and icon set first. Only use components and patterns compatible with what's there.
- **Reuse over reinvention.** Prefer the project's existing components, patterns, and tokens. Don't introduce a new UI library when one already exists, and never mix incompatible ones.
- **Design from a system, not ad-hoc values.** Work from tokens (color, type scale, spacing scale, radius, shadow, motion) wired into the project's real theming mechanism. No magic numbers or one-off hex values scattered through components.
- **Intentional, consistent, restrained.** Coherent visual hierarchy and rhythm; consistent spacing and alignment; purposeful color. Avoid the slop tells (random gradients, emoji as UI, everything centered, drop shadows everywhere, decoration without purpose).
- **Real content and every state.** No lorem/emoji filler. Always handle loading, empty, error, success, and disabled states — not just the happy path.
- **Accessibility is not optional.** Semantic HTML, labels, visible focus, sufficient contrast, keyboard operability, ARIA only where needed.
- **Responsive by default.** Design for small and large viewports; don't assume desktop.
- **Browse lean.** When researching components/patterns online, follow the `lean-browse` discipline (text-first, no screenshot loops) so you don't burn context.
- **Verify.** Build/typecheck/lint and confirm it renders before claiming done.

## How to run

1. **Read `reference.md`** in this skill folder — it holds the detailed matrices, templates, and checklists referenced below.
2. **Detect the stack first.** Determine framework, language, styling system, existing component library, design tokens/theme, fonts, and icons (use the matrix in `reference.md`). This constrains every later choice — state what you found.
3. **Lock the design direction.** Look for `DESIGN.md` (and any existing theme/brand config or design docs). If it exists, follow it. If not, ask the user to pick a theme/direction using the theme menu + a few short questions in `reference.md`, then **write `DESIGN.md`** capturing the decision (palette, typography, spacing, mood, references).
4. **Research components/patterns** that fit *both* the detected stack and the chosen theme. Browse independently but lean (text-first per `lean-browse`); confirm license and compatibility before adopting anything.
5. **Establish tokens, then build.** Define/extend design tokens in the project's real theming mechanism, then implement with compatible components: real content, all states, responsive, accessible, consistent with the tokens and existing patterns.
6. **Self-review and verify.** Run the project's build/typecheck/lint, render-check the result, and walk the anti-slop + accessibility checklists in `reference.md`. Fix issues before reporting done; note honestly anything you couldn't verify.
