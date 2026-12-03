# scordatura.io

Static export of the Scordatura website, originally built in Webflow.

## Structure

```
index.html              Home page
about/ archive/ blog/   Static pages, each as <page>/index.html
digital/ instagram/
learning/ newsletter/
podcast/
post/<slug>/            Blog posts (formerly Webflow CMS items)
post/rss.xml            Blog RSS feed
css/                    Webflow site stylesheet
js/                     Webflow runtime and jQuery
images/                 Images, fonts and video
documents/              Policy PDFs
```

Each page lives in its own folder as `index.html`, so links like `/about` work on any static host
(Netlify, Cloudflare Pages, GitHub Pages, etc.) without redirects.

## Local preview

Links between pages are root-relative (`/about`), so serve the folder rather than opening files
directly:

```sh
python3 -m http.server
```

Then open http://localhost:8000.

## Formatting

HTML and CSS are formatted with [Prettier](https://prettier.io) (config in `.prettierrc`; vendor
JS and media are excluded via `.prettierignore`):

```sh
npx prettier --write .
```

## Adding a blog post

Copy an existing `post/<slug>/` folder, rename it to the new slug, and edit its `index.html`
(title, meta tags, body). Then add the post to `blog/index.html`, `post/rss.xml` and, if it
should appear there, the blog section of the home page.

## Notes

- The newsletter signup (on `/newsletter`, linked from the header CTA, and as a pop-up on blog
  posts) is a Kit (ConvertKit) JavaScript embed: `scordatura.ck.page/b6c6dc38bc/index.js`. The form
  is rendered client-side, so it doesn't appear in the HTML. Kit loads its own reCAPTCHA.
- Social share images (`og:image`) and RSS image links use absolute `https://scordatura.io/...`
  URLs, which resolve once the domain points at the new host.
