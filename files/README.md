# mpkennedy.com

Static personal site. No build step, no dependencies: just `index.html` and `styles.css`.

## Run locally
Open `index.html` in a browser (or `python3 -m http.server` in this folder).

## Deploy with GitHub Pages
1. Push this folder's contents to the root of your repo.
2. Repo **Settings → Pages → Deploy from a branch → main / (root)**.
3. `CNAME` already points to `mpkennedy.com`. Delete that file if you don't want to use the custom domain.

## Add pictures
1. Drop image files into `assets/images/`.
2. In `index.html`, each project has `<img src="assets/images/NAME.jpg">`. Change `NAME` to your file name.
3. Until a file exists, the slot shows a grey placeholder, so nothing looks broken.

Tips: keep images under ~500 KB (JPG for photos, PNG for plots), roughly 16:9 for the main image.

## Add a section or project
Copy an `<article class="project">` block inside `#projects`, paste it, and edit. To add a whole new section, copy a `<section>` block and add a link in the `<nav>`.

## Change the look
Colors are variables at the top of `styles.css` (`--accent` is the blue). Dark mode follows the visitor's system setting.
