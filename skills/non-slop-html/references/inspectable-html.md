# Inspectable HTML

"Easy detect" means a human or a simple script can understand the document without running it.

## Document head (first 20 lines)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Specific title — not the brand slogan</title>
  <meta name="description" content="One sentence that matches the h1.">
  <!-- Constraint: workshop voice, ledger-green paper, IBM Plex pair. -->
</head>
```

`lang` is required. `title` is unique per page. Description is optional but must not repeat marketing fluff.

## Landmarks and heading rank

```html
<body>
  <a class="skip" href="#work">Skip to content</a>
  <header class="masthead">...</header>
  <main id="work">
    <h1>...</h1>
    ...
  </main>
  <footer class="colophon">...</footer>
</body>
```

- Exactly one `h1`.
- Do not skip ranks (`h1` then `h3`).
- `header`/`main`/`footer`/`nav`/`aside` instead of `<div id="header">`.
- Skip link is visible on focus.

## Region comments

Comment the start of a region with a stable word a maintainer would grep:

```html
<!-- masthead -->
<header class="masthead">...</header>

<!-- work -->
<main id="work">...</main>

<!-- colophon -->
<footer class="colophon">...</footer>
```

Do not comment every tag. Do not write `<!-- end header -->` unless the region is long enough to get lost.

## Class and id discipline

- Classes are lowercase words or short hyphenates describing role: `masthead`, `lede`, `note`, `folio`, `colophon`, `promo-band`.
- Ids are for skip targets, fragment links, and label `for` attributes. Do not id every wrapper.
- No BEM theatre (`c-Button c-Button--primary c-Button--lg`) on a one-file page.
- No utility piles.

Stable attribute order: `id`, `class`, then the attribute that makes the element itself (`href`, `src`, `type`, `for`), then the rest.

## Forms

```html
<label for="email">Email</label>
<input id="email" name="email" type="email" autocomplete="email" required>
```

Never placeholder-as-label. Never a `div` with a click handler submitting anything.

## Media

```html
<img
  src="portrait.jpg"
  width="480"
  height="640"
  alt="Maya Chen at the bench, holding the first casting.">
```

Width and height present so the page does not jump. Alt describes the job of the image, not "image of a person".

## CSS that reads as intention

- Tokens on `:root` named by role.
- Element selectors for document structure (`main`, `h1`, `p`, `a`).
- Classes only when an element has two jobs.
- No `!important`.
- `@media (prefers-reduced-motion: reduce)` if you shipped any animation.
- A print block that hides chrome and keeps measure readable, if the page is an essay or a handout.

## What to leave in the file so detection is easy

- Author or owner in the colophon.
- A date (`<time datetime="2026-09-05">5 Sep 2026</time>`).
- A sentence of provenance if the content is quoted or adapted.
- No hidden third-party scripts. If you must load a font from a CDN, it is the only external request and it is obvious in the head.
