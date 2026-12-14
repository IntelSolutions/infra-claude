---
name: website-ship-check
description: 'Pre-launch polish pass for websites — especially AI-generated / "vibecoded" sites. Audits and fixes the 20 most common ship blockers: horizontal scroll and mobile overflow, broken links/buttons, missing mobile menu, favicon, page titles, meta descriptions, footer links, custom 404, stale copyright year, oversized images, missing form success/error messages, placeholder text, dead nav items, non-clickable logo/phone/email, and per-page mobile optimization. Use this whenever the user says their site is "ready to ship", "about to launch", asks to "clean up", "polish", "audit", or "make production-ready" a website/landing page, mentions a vibecoded/Lovable/v0/Bolt/Cursor-built site, or asks about any of the individual items above — even if they only name one, run the full checklist and report the rest.'
---

# Website Ship Check

AI-built sites usually *look* done but leak quality in the same 20 places. This skill finds and fixes them in one pass. Most fixes are minutes each; the value is in not missing any.

## Workflow

1. **Discover the project.** Identify framework (plain HTML, React/Vite, Next.js, Astro, Svelte, WordPress theme…), where pages/routes live, the shared layout/header/footer components, global CSS, and the public/static folder. Fix things in the shared component, not page-by-page, whenever possible.
2. **Audit before editing.** Walk the checklist below and record each item as ✅ OK / 🔧 Fixed / ⚠️ Needs user input. Use grep plus, if available, a real browser (Playwright at 375px and 1280px widths) — many mobile issues only appear when rendered.
3. **Fix.** Make minimal, idiomatic changes matching the codebase's style. Don't redesign.
4. **Verify.** Rebuild/run, re-check mobile widths and links, and confirm nothing regressed.
5. **Report** with the template at the bottom.

Things needing real-world data (actual phone number, real copy, which form backend) → don't invent them. Flag as ⚠️ with exactly what's needed.

## The checklist

### Layout & mobile
1. **Horizontal scrolling** — at 375px, `document.documentElement.scrollWidth > clientWidth` should be false. Usual culprits: fixed `width`/`min-width` in px, `100vw` (includes scrollbar), wide tables/code/pre, unwrapped long URLs, absolutely positioned decorations, negative margins. Fix the culprit; use `overflow-x: hidden` on body only as a last resort since it masks bugs and breaks `position: sticky`.
2. **Mobile overflow** — individual elements spilling their container: images without `max-width:100%; height:auto`, flex rows without `flex-wrap`, grids with fixed column counts, text with no `overflow-wrap: anywhere`.
3. **Mobile menu** — nav must collapse into an accessible toggle (button with `aria-expanded`, `aria-controls`, keyboard-operable, closes on link click/Escape) below ~768px.
4. **Every page mobile optimized** — `<meta name="viewport" content="width=device-width, initial-scale=1">` present; check *every* route, not just home; tap targets ≥44px; body text ≥16px; no hover-only interactions.

### Links & interactivity
5. **Broken links** — crawl internal links (route exists?) and check external ones (status). Fix or remove; flag `href="#"` and empty `href`.
6. **Footer links** — footers are where AI dumps fake links (Privacy, Terms, Careers, social icons pointing to `#` or `twitter.com`). Point to real pages or remove.
7. **Broken buttons** — every `<button>`/CTA must do something: navigate, submit, or open something. Links that look like buttons should be `<a>`; actions should be `<button type="button">`.
8. **Clickable logo** — header logo links to `/` with an accessible name (`aria-label="Home"` or alt text).
9. **Clickable phone** — `<a href="tel:+15551234567">` using E.164 digits in href, human formatting in text.
10. **Clickable email** — `<a href="mailto:…">`.
11. **Unused navigation** — remove nav items pointing to nonexistent/empty sections or "Coming soon" pages.

### Forms & feedback
12. **Success messages** — after submit, show clear confirmation (inline, `role="status"`), reset the form, disable double-submit while pending.
13. **Error messages** — field-level validation messages tied via `aria-describedby`, plus a network/server failure message. Check the form actually posts somewhere; a form that silently does nothing is a ⚠️.

### Content & metadata
14. **Placeholder text** — grep for `lorem`, `ipsum`, `placeholder`, `TODO`, `Your Company`, `Acme`, `John Doe`, `example.com`, `123-456-7890`, `555-`, `[Insert`, `Lorem`. Replace with real content if known, else ⚠️ list them.
15. **Page titles** — unique, descriptive `<title>` per page (`Page — Brand`), not the framework default ("Vite + React", "Create Next App").
16. **Meta descriptions** — unique ~120–160 char `<meta name="description">` per page; add basic Open Graph tags while there.
17. **Favicon** — replace framework default (vite.svg, Next triangle) with the site's logo; include `favicon.ico`/`.svg` and `apple-touch-icon` (180px). If no logo asset exists, generate a simple monogram SVG and flag it.
18. **Custom 404** — framework-appropriate (`app/not-found.tsx`, `pages/404`, `404.html`, catch-all route in React Router) with site layout and a link home. For static hosts/SPAs, mention the host config (e.g. Netlify `_redirects`, Vercel rewrites).
19. **Copyright year** — make it dynamic (`new Date().getFullYear()` or build-time equivalent) rather than hardcoded.
20. **Compress images** — find images >200KB or with dimensions far beyond display size. Convert to WebP/AVIF, resize, add `width`/`height` (prevents layout shift), `loading="lazy"` below the fold, and meaningful `alt`. Use the framework's image component if one exists.

## Report template

```
# Ship check — <site name>

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Horizontal scrolling | 🔧 Fixed | hero `width:1440px` → `max-width:100%` |
...

## Needs your input
- <item>: <exactly what's needed, where it goes>

## Verified
- <how you checked: widths tested, links crawled, build passed>
```

Keep the report short; the table is the deliverable.
