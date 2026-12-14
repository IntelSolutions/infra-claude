---
name: non-slop-html
description: Build static HTML pages and small sites that look handmade instead of generic AI slop, with readable semantic source that is easy to inspect in view-source. Trigger on HTML builds, landing pages, personal sites, anti-slop web design, handmade pages, inspectable markup, or requests to avoid the default AI website look.
metadata:
  type: workflow
  version: "1.0"
---

# Non-Slop HTML

Produce small, complete HTML documents that a human would be proud to View Source. Distinctive visual voice. Semantic, unminified markup. No framework ceremony. No SaaS-template aftertaste.

Default output is a single self-contained `.html` file (CSS in a `<style>` block, JS only if the page actually needs it). Split files only when the user asks.

Read `references/slop-tells.md` before writing. Read `references/inspectable-html.md` when structuring markup. Start from a small hand-written skeleton rather than the default aesthetic. Before finishing, check the file against every tell in `references/slop-tells.md` and fix each hit that is not an intentional exception.

## Hard rules

- Ship working HTML. Open it in a browser in your head. Headings, contrast, overflow, and print all have to survive.
- One idea per page. If you need a nav of six items, you probably built a product, not a page.
- Real words only. No "empower", "seamless", "unlock", "next-generation", "reimagine", "delve", "landscape", "robust", "leverage", "cutting-edge", "elevate", "journey".
- No Inter, Roboto, Poppins, Montserrat, Open Sans, Lato, Geist, or system-ui-only stacks as the display face. Pair one characterful display face with one readable text face. Load fonts from a real source and declare a fallback stack.
- No purple-on-white hero, no indigo gradient buttons, no three equal feature cards with line-icons, no floating cookie toast, no "Trusted by" logo row of gray Fortune-500 marks you do not have permission to use.
- No Lorem ipsum. No fake metrics ("10x faster", "50k+ teams"). No stock-photo people pointing at laptops.
- Markup is the interface for "easy detect". A stranger must be able to read the source and know what every region is for. Use real landmark elements, real heading rank, real lists, real label/input pairing.
- Do not minify. Do not obfuscate class names. Do not generate utility-class soup (flex items-center justify-between gap-4 p-8 rounded-2xl shadow-xl) as the design system.
- Prefer CSS you could explain out loud. Custom properties for the palette and type scale. Grid or a simple stack. Almost no absolute positioning.
- Motion is optional and small. No scroll-jacking, no full-page parallax, no auto-playing video.

## Process

1. Name the page. One sentence the page must say if everything else is deleted. Write that sentence first. It becomes the title, the h1 (or a close paraphrase), and the first paragraph.
2. Pick a constraint. Choose two of: unusual type pairing, limited palette (2-3 colors plus paper), asymmetric layout, editorial density, tactile texture (paper grain, ink, ruled lines), or a specific era (1970s catalog, 1990s academic, 2000s personal homepage — never "2024 SaaS"). State the constraint in an HTML comment at the top of the file.
3. Structure before style. Landmarks in this order unless the content forbids it: header (identity plus one line), main (the work), optional aside, footer (who made this, when, how to reach them). Heading rank is consecutive. No skipped levels.
4. Write the copy as if it will be quoted. Short sentences. Specific nouns. Cut any sentence that could appear on a competitor's site unchanged.
5. Style from type, not from components. Set html font-size and a type scale. Measure body text to 55-70 characters. Line-height 1.4-1.6 for body, tighter for display. Then add color. Then add one decorative move, not five.
6. Make source inspectable. See `references/inspectable-html.md`. Region comments, stable ids, visible skip link, lang on html, real favicon or none (never a broken favicon 404).
7. Scan. Walk the file against `references/slop-tells.md` (grep for the listed classes, colors and phrases). Treat hits as defects unless you can defend them in one sentence.
8. Deliver. Give the user the file path and a short note naming the constraint, the type pairing, and anything you deliberately left unfinished.

## Visual voice (choose, do not average)

Pick one lane and commit. Mixing lanes is how slop happens.

- Editorial — wide margins, drop cap or running header, serif body, rules and folios, article rhythm.
- Workshop — monospace notes, stamped headings, graph paper or blueprint grid, limited ink colors.
- Homestead — personal homepage energy, handmade links, a dated last-updated line, a photo that is actually of the subject.
- Poster — one giant word, huge contrast, almost no chrome, the page is the poster.
- Catalog — numbered items, spec-like rows, tight tables, prices or measurements if they exist.

If the user did not pick a lane, infer one from the subject. A tools page is Workshop. A talk or essay is Editorial. A personal bio is Homestead.

## CSS baseline (adapt, do not paste blindly)

Put tokens on :root. Name them after roles, not hues (--ink, --paper, --accent, --rule), so a later palette swap does not require hunting hex codes.

```css
:root {
  --paper: #f4efe6;
  --ink: #1c1814;
  --accent: #9a3b2f;
  --rule: color-mix(in srgb, var(--ink) 18%, transparent);
  --font-display: "Source Serif 4", "Iowan Old Style", Georgia, serif;
  --font-body: "Source Serif 4", Georgia, serif;
  --font-mono: "IBM Plex Mono", ui-monospace, monospace;
  --step-0: 1.125rem;
  --measure: 38rem;
}
body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: var(--step-0);
  line-height: 1.55;
}
main { width: min(var(--measure), calc(100% - 2.5rem)); margin-inline: auto; }
```
