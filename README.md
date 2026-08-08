# jamesbigney.com

Hand-coded one-page site. No build step, no framework — plain HTML and CSS.
Hosted free on GitHub Pages at the custom domain `jamesbigney.com`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site. All copy lives here. |
| `style.css` | All styling. Colors are CSS variables at the very top. |
| `404.html` | Shown for bad URLs. |
| `CNAME` | Tells GitHub Pages to serve jamesbigney.com. **Don't delete this.** |
| `favicon.svg` | Browser tab icon. |
| `robots.txt` / `sitemap.xml` | For Google. |

## Before it goes live — replace these

1. **Phone number.** Search `435) 000-0000` in `index.html` — it appears in 2 places,
   plus `tel:+14350000000` in each link. Put the real number in both.
2. **Recent work.** Three placeholder cards in the `#work` section. Replace each
   `<div class="card__shot">` with `<img class="card__shot" src="img/name.jpg" alt="...">`
   and update the heading and line of text.
3. **Niche wording.** The site is aimed at home service companies. If the niche
   changes, edit: the `<title>`, the meta description, the `.eyebrow` list in the hero,
   and the "Prepared for" field in the ticket header.

## Setup on GitHub Pages

1. Upload every file to the repo root (`jamesbigney.github.io`).
2. Settings → Pages → Source: **Deploy from a branch**, `main` / `/ (root)`.
3. Settings → Pages → Custom domain: `jamesbigney.com` (the CNAME file does this too).
4. Tick **Enforce HTTPS** once the domain check passes.

## DNS at NameHero

Four A records on the bare domain (`@`), plus one CNAME:

```
A     @     185.199.108.153
A     @     185.199.109.153
A     @     185.199.110.153
A     @     185.199.111.153
CNAME www   jamesbigney.github.io
```

**Leave every MX record and the mail/SPF/DKIM/DMARC records alone** — those run the
`james@jamesbigney.com` email. Touching them takes the inbox down.

## Editing later

Change the file, commit, and it redeploys in about a minute. Hard-refresh
(Ctrl+Shift+R) if the old version is cached.

## Adding a contact form

There's no server, so a plain `<form>` won't send. Use Formspree or Web3Forms —
both have a free tier, both are one line of HTML pointing at their endpoint.
