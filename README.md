# codepoetlabs.com

The Code Poet Labs website: plain HTML and CSS, no build step, for GitHub Pages.

| Address | File |
|---|---|
| `/` | `index.html`: the poem (one line for each app) and a panel for each app |
| `/pagesong/`, `/pagesong/privacy/`, `/pagesong/support/` | Pagesong's pages. The privacy policy has to say the same as the Privacy screen in the app |
| `/support/` | Help and privacy links for every app |
| `404.html` | Shown for a wrong address |

To add an app: add a line to the poem, a `<section class="app">` with its two colors in `assets/site.css`, and its links in `support/index.html`.

Fonts are Newsreader and Instrument Sans (SIL Open Font License, `assets/font-licenses.txt`).

Preview: `python3 -m http.server 8790` in this folder, then open http://localhost:8790

## Domain
`CNAME` holds the domain. In GoDaddy's DNS, the `@` A records go to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153, and `www` is a CNAME to the GitHub account's `github.io` address. Leave the MX and TXT records alone: they are for email.
