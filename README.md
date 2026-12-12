# Kowoto — public site

This repository holds the public web pages for Kowoto (App Store id 6802379102), and the
browser build of the game.

GitHub Pages publishes this repository from the `main` branch, at the root folder, on
`kowoto.com` (see `CNAME`).

## Pages

| Page | URL |
| --- | --- |
| Home and support | https://kowoto.com/ |
| The game | https://kowoto.com/play/ |
| Privacy Policy | https://kowoto.com/privacy/ |
| Terms of Use | https://kowoto.com/terms/ |

## The game at /play

`play/index.html` is generated, not edited by hand. It is `mul.html` from the private
`kowoto` repository plus a browser-only `<head>` (manifest, smart app banner, Open Graph)
and a few CSS shims (`100dvh`, no pull-to-refresh, long-press on the score card).

Regenerate it after any change to `mul.html`:

```
git clone git@github.com:Robertoarce/kowoto.git
cd kowoto
node store-assets/tools/web-build.mjs --out ../kowoto-privacy/play
node store-assets/tools/web-smoke.mjs --dir ../kowoto-privacy --play
```

The smoke test boots the built page over HTTP in headless Chrome at phone and desktop
sizes, plays one round, and fails loudly on console errors. Commit the regenerated
`play/index.html` here.

The three icons (`icon-180.png`, `icon-192.png`, `icon-512.png`) are static: they only
change when the app icon does.

The game is one self-contained HTML file with no backend, no accounts, no cookies and no
third-party requests, so playing it collects nothing.

## Why this repository exists

The Apple App Store listing points at these pages. Apple needs the privacy policy link to work.

The pages used to live in the `gh-pages` branch of the private `kowoto` repository. GitHub Pages does not publish a site from a private repository on the free plan. That is why the old links returned 404.

This repository is public, so Pages publishes it.

## Editing

The marketing pages are each one `index.html` file with no build step. Commit to `main` and
GitHub publishes the change in about one minute.

When you change the Privacy Policy or the Terms of Use, update the "Last updated" date on the page.

## Contact

support@kowoto.com
