# Personal site

The source for [connormulholland.com](https://connormulholland.com): a static
portfolio site with a short landing page and long-form write-ups of individual
projects, served by Cloudflare Workers static assets.

Hand-written HTML and CSS. No framework, no build step, no dependencies.

---

## Why no build step

This is text and links. Plain files deploy quickly, failures have obvious causes,
and there is no dependency tree to keep patched. A build can be added later if
the content ever justifies it.

---

## Structure

```
.
├── public/                         Everything that is served
│   ├── index.html                  Landing page
│   ├── 404.html                    Not-found page
│   ├── styles.css                  Single stylesheet for every page
│   └── projects/
│       ├── this-site/
│       │   └── index.html          Project write-up
│       ├── homelab/
│       │   └── index.html          Project write-up
│       ├── remote-access/
│       │   └── index.html          Project write-up
│       ├── rihla-fragrances/
│       │   └── index.html          Project write-up
│       ├── shortener/
│       │   └── index.html          Project write-up
│       └── shortener-infra/
│           └── index.html          Project write-up
└── wrangler.jsonc                  Cloudflare configuration
```

Each project write-up lives in its own directory as `index.html`, so URLs are
`/projects/shortener/` with no file extension.

Adding a project means creating a directory under `public/projects/`, copying an
existing write-up as a starting point, and linking to it from the landing page
and the 404 page.

The identity and mail write-up is still to be written, so its link does not
resolve yet.

---

## Styling

All styling is in one stylesheet. The colours are five custom properties at the
top:

```css
--ink      /* body text */
--paper    /* page background */
--muted    /* dates, metadata, secondary text */
--accent   /* links only */
--rule     /* hairlines and the timeline spine */
```

Changing those five values re-themes the entire site.

A few structural classes carry meaning rather than decoration and are worth
knowing before editing:

| Class | Use |
|---|---|
| `.timeline` / `.entry` | Dated sequences such as roles and certifications. The vertical rule encodes chronology, so don't use it for unordered lists. |
| `.flow` / `.flow-stage` | Pipeline and process diagrams. Built in HTML rather than as an image, so it reflows on a phone, stays selectable, and needs no JavaScript. |
| `.tree` / `.code` | File trees and code. Monospace here preserves alignment the content depends on. |
| `.aside` | An observation pulled out of the narrative, marked with the same tick as timeline bullets. |

The stylesheet includes print rules, so pages print cleanly to PDF.

---

## Local development

Run from the repository root:

```bash
npx wrangler dev
```

This serves `public/` locally with the same asset and 404 handling as the live
site. Wrangler needs Node.js, but the site itself has no dependencies.

---

## Deployment

The repository is connected to Cloudflare through its Git integration, so there
is no workflow file or deployment secret in the repository.

- A push to `main` deploys to the live site.
- Other branches, usually `staging`, get a preview deployment to check a change
  on the real hosting before it is merged into `main`.

The configuration is in [`wrangler.jsonc`](wrangler.jsonc):

| Setting | Effect |
|---|---|
| `assets.directory` | Only `public/` is uploaded and served. |
| `assets.not_found_handling` | `404-page` returns `404.html` with a 404 status for unmatched paths. |

There is no Worker script: Cloudflare serves the files directly.

---

## History

The site was first hosted on Azure Static Web Apps and deployed by GitHub
Actions. It moved to Cloudflare after Cloudflare was already in use for DNS on
other domains, and a separate site had shown how easy the workflow and
integration were.

---

## Notes

**TLS is handled by the platform.** Cloudflare issues and renews the certificate
for the custom domain.

**Everything here is public**, including the full commit history. Treat every
commit as already published: a draft containing a phone number or address stays
visible in the log even after the file is changed.
