# elkholoud.org — "coming soon" page

The temporary landing page for **https://elkholoud.org** while the Center El Kholoud system is under
development: one self-contained animated page (`index.html`, about 65 KB, no external requests).

- Hosted with **GitHub Pages** from the `main` branch (root). `404.html` is a copy, so any path shows the scene.
- The scene: an engineer seen from behind at a wall of development screens; a looping story
  (calm → alert → chaos → fixed). The only text on the page is the logo. Sound is on by default and
  starts with the visitor's first tap or key press (browsers do not allow it earlier); the speaker
  icon mutes it. With "reduce motion" on, visitors get a still, silent scene.
- The app captures on the screens are heavily blurred on purpose.

## Updating it
Replace `index.html` (and `404.html` with the same file) and push to `main`; the site updates in about a minute.

## DNS (GoDaddy)
| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | kholoud2027.github.io |

## When the real website launches
Point the domain at the real site (see `kholoud-web/DEPLOY.md`, Cloudflare Pages) and archive this repository.
