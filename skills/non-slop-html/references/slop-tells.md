# Slop tells

Use this as a pre-write ban list and a post-write audit. A page can survive one tell. Three tells means rewrite the section.

## Copy

Banned or near-banned stems: empower, seamless, unlock, supercharge, next-generation, reimagine, delve, landscape (as metaphor), robust, leverage, cutting-edge, elevate, journey, holistic, ecosystem (when you mean product), utilize, streamline, transformative, innovative, world-class, best-in-class, revolutionize, harness, tapestry, realm, testament, underscore, pivotal, foster, showcase.

Fake social proof: "Trusted by 10,000+ teams", star ratings with no source, testimonials attributed to "Sarah M., VP of Growth".

Feature-grid captions that describe the software category instead of this page's job ("Fast. Secure. Scalable.").

Headlines that work for any company: "Build the future", "Welcome to the next era of X", "Everything you need to Y".

## Type

Default slop stack: Inter, Geist, Roboto, Poppins, Montserrat, Open Sans, Lato, Nunito, Plus Jakarta Sans, Space Grotesk used as a "quirky" display with Inter body.

Only system-ui, with a 720-weight hero and 400-weight gray body.

Type that never changes size except by Tailwind step (text-4xl / text-lg / text-sm).

All-caps tracking-widest eyebrow labels ("OUR MISSION").

## Color and surface

Indigo / violet / electric purple on white.

Neon gradient text (especially on the h1).

Glass cards over a blurred mesh or aurora background.

Every surface a rounded-2xl white card with shadow-xl.

Dark mode that is just `#0b0f19` plus `#7c3aed`.

## Layout chrome

Full-bleed hero, then 3-column feature grid, then logo wall, then testimonial carousel, then pricing trio, then FAQ accordion, then newsletter field.

Sticky frosted nav with Get Started button.

Cookie banner and chat widget on a 600-word page.

Identical vertical rhythm: 96px padding, 24px gaps, center-aligned everything.

## Markup and tooling

Tailwind CDN (`cdn.tailwindcss.com`) on a static page.

Bootstrap, Material, or Chakra class names.

Hashed CSS modules (`Hero_title__a3f2`).

`<div>` soup: clickable divs, headingless banners, `<span>` used as a button.

Inline SVG icon sprites of generic stroke-2 heroicons in every column.

Comments like `<!-- Hero Section -->` above a div called `hero` and nothing else of use.

Minified single-line HTML.

Missing `lang`, missing `title` that is not "Document" or "Landing Page".

## Images

Generated smiling founders. Hands-on-laptop stock. Abstract 3D blobs. Unsplash of a desk with a plant.

Images with no dimensions, no alt, and a 2MB file for a 240px slot.

## Motion

Fade-up-on-scroll for every block.

Hover scale(1.05) on cards.

Autoplay background video with no captions and no pause control.

## How to replace a tell

- Swap the banned word for a concrete noun and a verb you can photograph.
- Swap the type stack for one display face with a visible personality (source of the face goes in a comment).
- Swap the 3-column grid for a single column with a numbered list, a table, or an asymmetric two-column where one column is a note.
- Swap the testimonial for a named source with a date, or delete it.
- Swap the mesh background for paper, a rule, or a repeating pattern at 4–8% opacity.
