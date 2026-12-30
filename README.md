# CoolCaps website

The CoolCaps one-page site, hosted with GitHub Pages at https://coolcaps.minervaeds.com

## Files

| File | What it does |
|---|---|
| `index.html` | The whole website (HTML, CSS and JavaScript in one file) |
| `icon.png` | The CoolCaps logo, also used as the browser tab icon |
| `CNAME` | Tells GitHub Pages to serve the site at `coolcaps.minervaeds.com` |
| `.nojekyll` | Tells GitHub to publish the files as they are, with no Jekyll build |

## Setup

1. Create a new GitHub repository (for example `coolcaps`) and upload all four files to the top level of the `main` branch. `.nojekyll` starts with a dot, so it may be hidden on your computer; GitHub's "Add file > Upload files" page accepts it if you drag in the whole folder.
2. In the repository go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
3. Still in **Settings > Pages**, check that Custom domain shows `coolcaps.minervaeds.com` (the CNAME file fills it in). If not, type it in and save.
4. At the DNS provider for `minervaeds.com`, add one record:

   | Type | Name / Host | Value / Target |
   |---|---|---|
   | CNAME | `coolcaps` | `YOUR-GITHUB-USERNAME.github.io` |

   Use the GitHub username or organization that owns the repository, with no repository name and no `https://`.
5. Wait for DNS to update (usually minutes, up to 24 hours). When GitHub shows the DNS check as successful, tick **Enforce HTTPS**.

Optional but recommended: verify `minervaeds.com` under your GitHub account's **Settings > Pages > Verified domains**, so no one else can claim subdomains of it.

## Updating the site

Edit `index.html` (or replace `icon.png`) and commit to `main`. GitHub republishes within a minute or two.

## Notes

- The contact form is not connected to anything yet; it only shows a message pointing visitors to the team email. To make it send emails, connect it to a form service such as Formspree and set the form's `action` to the address they give you.
- Fonts load from Google Fonts, so no font files are needed.
