# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A static portfolio site: a landing page plus long-form project write-ups, in hand-written HTML and one stylesheet. There is no framework, build step, package manifest, linter or test suite. Keep it that way unless asked otherwise.

## Public repository

Both the site and the repo, including its full history, are public.

- Never publish the owner's employer, in page content, comments, commit messages or any tracked file. Describe the job by role and skills only.
- Don't add an email address, phone number or street address. The site links to GitHub and LinkedIn only, with no contact form.

## Commands

Run from the repo root:

```bash
npx wrangler dev       # local server with the same asset and 404 handling as production
npx wrangler deploy    # publishes to the live site; only when asked
```

## Hosting

The site (connormulholland.com) is served by Cloudflare Workers static assets, configured in `wrangler.jsonc`. There is no Worker script. Only `public/` is served, and unmatched paths return `public/404.html` with a 404 status.

Deployment is through Cloudflare's Git integration: a push to `main` goes live, and other branches (usually `staging`) get preview deployments.

The site was migrated from Azure Static Web Apps. The Azure references in the `shortener` and `shortener-infra` write-ups describe those projects, not this site's hosting.

Changes are pushed to a `staging` branch first for a preview, then merged into `main`. The owner usually deletes `staging` after merging, so it may need to be created.

## Page structure

- Each project is `public/projects/<slug>/index.html`, served at `/projects/<slug>/`.
- There are no templates or includes. The `<head>`, skip link, masthead and footer are duplicated in every page, so a shared change must be made in each one.
- A project is listed by hand in two places: the project list in `public/index.html` and the nav list in `public/404.html`.
- Both lists link to `homelab`, `remote-access` and `identity`, which are still to be written. The owner will provide notes; leave the broken links until then.
- Use root-relative references (`/styles.css`, `/projects/shortener/`).
## Styling and writing

`public/styles.css` styles every page. Colours and layout values are custom properties in `:root`; changing the five colour tokens re-themes the site. It includes print rules.

Reuse the existing patterns, whose meanings are deliberate:

| Class | Use |
|---|---|
| `.timeline` / `.entry` | Dated sequences only; the vertical rule means chronology |
| `.flow` / `.flow-stage` | Pipeline and process diagrams, built in HTML rather than images, no JavaScript |
| `.tree` / `.code` | File trees and code, wrapping a `<code>` element |
| `.aside` | An observation pulled out of the narrative (inside `.prose`) |
| `.skills` / `.skill-group` | Grouped term and description lists, including a write-up's stack |

`--accent` is for links only.

Don't add HTML comments: they are visible in page source. Project titles use "—" and must match across the home page, 404 page, `<h1>` and `<title>`. Security headers, including a strict CSP that blocks scripts and inline styles, are in `public/_headers`. Write-ups use Australian English (`lang="en-AU"`) and cover what the project is for, how it works, the decisions made, what broke, and known limitations. They are claims about the owner's real work, so don't invent details: ask when information is missing.
