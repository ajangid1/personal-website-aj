# adi.xyz — personal site

Editorial-style personal site. Plain HTML + CSS, no build step. The only
JavaScript is the contact form's validation and submit handler.

## Structure

```
adi-website/
├── index.html       homepage (bio + photo + section links)
├── resume.html      education, experience, selected work 
├── 404.html         not-found page (root-relative links; hosts serve it automatically)
├── writing.html     post index, grouped by year
├── contact.html     contact form (posts to Web3Forms)
├── style.css        page styles, light + dark (same colors/type as the post styles)
├── photo3.jpg       homepage portrait (440×520, ~27 KB)
├── originals/       source photos (not used by the site; don't deploy)
└── posts/
    ├── migraines.html
    ├── blood-cancer-landscape.html   long-form post with inline SVG figures
    └── blood-cancer-landscape.css    shared styles for every post (posts don't load style.css)
```

## Before shipping

- **Open Graph image.** Add an `og.jpg` (1200×630) and a
  `<meta property="og:image" content="og.jpg">` tag in each page's `<head>`
  if you want link previews to render nicely.
- Don't upload `.DS_Store` or `originals/` (source photos, not used by the site).

## Photo

The homepage shows `photo3.jpg` at 220×260 (pre-cropped from `originals/photo3.webp`).
To swap it, export roughly 440×520 (2x for retina) and keep it under ~100 KB.

## Contact form

`contact.html` posts to Web3Forms. The `access_key` is meant to be public.
A hidden `botcheck` checkbox acts as a spam honeypot.

## Design

Pages (`style.css`) and posts (`posts/blood-cancer-landscape.css`) share one
design: same colors, fonts, nav, reading column (650px) and footer. They're two
files because the post styles are scoped to `.bcl-page` and the page styles use
a reset that would break the posts. If you change a color or size in one, mirror
it in the other.

## Typography

- **Serif:** Newsreader (Google Fonts) — designed for digital reading
- **Mono:** JetBrains Mono (Google Fonts)
- Both load via the `<link>` in each page's `<head>`. To self-host instead
  (faster, no third-party requests), grab the woff2 files from
  google-webfonts-helper and swap the link tag for `@font-face` rules in
  `style.css`.

## Deployment

Static site, drop anywhere:

- **Vercel** — `vercel deploy` from the directory. Free tier is plenty.
- **Netlify** — drag-and-drop the folder into netlify.com/drop.
- **GitHub Pages** — push to a `username.github.io` repo.
- **Cloudflare Pages** — connect a git repo.

All four are free for a site this size and ship in under five minutes.

## Domain

Whichever host you pick, point your domain at it via their DNS docs.
`.xyz` is cheap and fine; `.co` reads more serious; avoid `.io` unless
you really want to.

## Adding a new blog post

1. Copy `posts/migraines.html` (it uses the shared post styles in `posts/blood-cancer-landscape.css`) to a new filename
   (e.g. `posts/your-new-post.html`)
2. Update the `<title>`, `<meta name="description">`, `.article-meta`,
   `.article-title`, `.article-subtitle`, and the `.article-body` content
3. Add a new entry to `writing.html`:

```html
<div class="entry">
  <div class="entry__date">may 17</div>
  <div>
    <a class="entry__title" href="posts/your-new-post.html">Your post title</a>
    <p class="entry__subtitle">Optional one-line hook.</p>
  </div>
</div>
```

## Migrating to Astro later

When you get tired of editing HTML by hand for every post, Astro will let
you write `.md` files in `src/content/writing/` and template the article
layout once. The design system in `style.css` ports over unchanged. Worth
doing once you have ~10 posts.

## Browser support

Modern evergreen browsers. Uses CSS Grid, `clamp()`, `minmax()`, custom
properties, and `prefers-color-scheme`. No polyfills needed for anything
shipped in the last five years.

## Accessibility notes

- Semantic landmarks (`<main>`, `<nav>`, `<header>`, `<footer>`, `<article>`)
- Visible focus ring on all interactive elements
- `aria-current="page"` on the active nav link
- Dark mode follows system preference
- Body text is 17px / 1.65 line-height — comfortable for long-form reading

Add `aria-label` to the photo if you replace it with something other than a
portrait.
