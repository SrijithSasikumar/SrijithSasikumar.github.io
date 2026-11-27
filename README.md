# Srijith Sasikumar — academic website

Static site: `index.html` + `img/`. No build step.

## Publish on GitHub Pages (about 5 minutes)

1. Sign in to GitHub and create a new **public** repository named exactly
   `<your-github-username>.github.io` (e.g. `srijith-s.github.io`).
2. On the new repo page, click **uploading an existing file**.
   Drag in the contents of this folder (`index.html`, `img/`, `.nojekyll`, `README.md`),
   not the folder itself, so `index.html` sits at the top level. Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to
   **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
4. After 1–2 minutes the site is live at `https://<your-github-username>.github.io`.

Pages: `#home`, `#research`, `#publications`, `#talks`, `#awards`, `#cv`
(e.g. `https://<username>.github.io/#publications`).

## Custom domain (optional)

Buy a domain (e.g. `srijithsasikumar.com`), then in **Settings → Pages → Custom domain**
enter it and follow GitHub's DNS instructions. Tick **Enforce HTTPS** once it appears.

## Updating

- **Publications:** edit the `pubs` list near the bottom of `index.html`.
- **Award photos:** edit the `photos` list and add images to `img/`.
- **News, talks, awards, CV:** plain HTML sections, each marked with a comment
  (`<!-- TALKS -->`, `<!-- AWARDS -->`, …).

Edit a file directly on GitHub (pencil icon) and commit; the site updates within a minute or two.
