# Quantum Safe IIoT — website

Source for **https://www.quantumsafeiiot.org**, a plain static site (HTML + CSS + a little JavaScript).
There is no build step: GitHub Pages serves these files exactly as they are.

```
index.html                     Home page
quantum-threat/index.html      Quantum Threat blog page        → /quantum-threat/
research/<name>/index.html     One page per research item      → /research/<name>/
404.html                       "Page not found" page
assets/css/style.css           All styling (colours are at the top)
assets/js/main.js              Mobile menu button
assets/img/                    Pictures, logo, favicon
CNAME                          Tells GitHub Pages your domain
.nojekyll                      Tells GitHub Pages to serve files as-is (no Jekyll)
sitemap.xml, robots.txt        For search engines
```

---

## 1. Put the site on GitHub

**Option A – in the browser**
1. On GitHub, click **New repository** (any name, e.g. `quantumsafeiiot.org`), make it **Public**, and create it.
2. Click **uploading an existing file**, drag in *everything inside this folder* (including the `assets`, `research` and `quantum-threat` folders and the `CNAME` / `.nojekyll` files), then **Commit changes**.
   - Hidden files such as `.nojekyll` are sometimes skipped by drag-and-drop on macOS. If it is missing after upload, click **Add file → Create new file**, name it `.nojekyll`, leave it empty and commit.

**Option B – with git**
```bash
cd quantumsafeiiot-site
git init
git add .
git commit -m "Quantum Safe IIoT website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## 2. Turn on GitHub Pages

Repository → **Settings → Pages**
- **Source:** Deploy from a branch
- **Branch:** `main`, folder `/ (root)` → **Save**

After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`
(all links are relative, so it works there too).

## 3. Connect your domain

The `CNAME` file already contains `www.quantumsafeiiot.org`.

1. **Settings → Pages → Custom domain:** enter `www.quantumsafeiiot.org` → **Save**.
2. At your **domain registrar / DNS provider**, first remove the records that currently point the domain to **Google Sites** (usually a `www` CNAME to `ghs.googlehosted.com`), and remove the custom URL in Google Sites' settings. Then add:

| Type  | Name / Host | Value                         |
|-------|-------------|-------------------------------|
| CNAME | `www`       | `<your-username>.github.io`   |
| A     | `@`         | `185.199.108.153`             |
| A     | `@`         | `185.199.109.153`             |
| A     | `@`         | `185.199.110.153`             |
| A     | `@`         | `185.199.111.153`             |
| AAAA  | `@` (optional) | `2606:50c0:8000::153`      |
| AAAA  | `@` (optional) | `2606:50c0:8001::153`      |
| AAAA  | `@` (optional) | `2606:50c0:8002::153`      |
| AAAA  | `@` (optional) | `2606:50c0:8003::153`      |

   With both `www` and the bare domain set up, `quantumsafeiiot.org` redirects to `www.quantumsafeiiot.org`.
   (Addresses from GitHub's docs, *Managing a custom domain for your GitHub Pages site* — check there if anything has changed.)
3. Wait for DNS to update (minutes to a few hours). When **Settings → Pages** shows the DNS check as successful, tick **Enforce HTTPS**.
4. Recommended: verify the domain under your GitHub account **Settings → Pages → Add a domain**, so nobody else can claim it if Pages is ever switched off.

---

## Editing the site

You can edit any file directly on GitHub (open it → pencil icon → **Commit changes**). The live site updates about a minute later.

### Write the one-page description for a research item
Open `research/<name>/index.html` and replace the **[bracketed]** text:
- the title, tagline and topic in the banner near the top,
- the four sections **Overview / The Problem / Our Approach / Key Results**,
- the **Paper at a glance** box (venue, authors, keywords),
- the **key figure**: put the image in `assets/img/research/` and replace the dashed placeholder `<div>` with the `<img>` line shown in the comment just above it.

For an ongoing paper, when it is published, replace
`<p class="btn btn--block btn--disabled">Full paper coming soon</p>` with
`<a class="btn btn--block" href="https://doi.org/...">Read the full paper →</a>`
and change the badge from `badge--ongoing` / `Ongoing` to `badge--published` / `Published` (here and on the home-page card).

### The placeholder research slot (`research/new-research/`)
1. Fill in its page as above.
2. On the home page (`index.html`), edit its card: the `[Topic]`, `[Research title]` and `[Short description…]` text.
3. At the bottom of `research/dilisaes/index.html`, change `Next: [Research title] →` to the new name.
4. Optional: to give it a nicer address, rename the folder (e.g. `research/my-paper/`) and update the links to it in `index.html`, `research/dilisaes/index.html` and `sitemap.xml`.

### Add another research page
1. Copy a research folder (e.g. `research/new-research/` → `research/my-new-paper/`) and edit it.
2. Copy one `<article class="card">…</article>` block in the **research** section of `index.html`, and change its picture, text and link (`research/my-new-paper/`).
3. Update the **Next →** link at the bottom of the page before it, and point the new page's **Next →** at the following one.
4. Add the address to `sitemap.xml`.

### Add a blog article
In `quantum-threat/index.html`, copy one `<article class="article-card">…</article>` block and change the picture, date, title, summary and Medium link.

### Pictures
All pictures are in `assets/img/`. To replace one, upload a new file with the **same name** (or change the `src` in the HTML). Banner backgrounds (`hero.jpg`, `advancement-bg.jpg`) are referenced in `assets/css/style.css`.

### Colours and fonts
The colour variables are at the top of `assets/css/style.css` (`--slate`, `--accent`, etc.). Headings use Impact (with Anton as the web fallback); body text uses Lato.

### Contact details
The footer is repeated at the bottom of every HTML page. Search for `Contact` and edit each page (or use your editor's find-and-replace across files).

## Preview on your own computer
```bash
cd quantumsafeiiot-site
python3 -m http.server 8000
```
Then open http://localhost:8000. (Opening the HTML files by double-clicking works too, but folder links like `research/iosha/` only work through a server.)


## English and Japanese pages

English pages remain at the original URLs. Japanese pages mirror them under `ja/`.
When changing page content, update both language versions and keep the EN / 日本語 links pointing to the corresponding page.
The `<link rel="alternate" hreflang="...">` entries in each page and both language URLs in `sitemap.xml` help search engines discover the two versions.
