# Installing the new HistoryInCode landing page

## Files
- `index.html` – the new landing page (all CSS is inside it).
- `images/ecw-sieges-map.jpg` – the thumbnail (1000 x 579 px, about 105 KB).

## Steps (GitHub website, no tools needed)
1. Open your repository `historyincode.github.io` on github.com and make sure you are on the `main` branch.
2. **Check for an existing home page.** Your current page looks like it is built from a Markdown file (probably `index.md` or `README.md`) with a Jekyll theme.
   - If there is an `index.md` in the root, delete it, or rename it `index-old.md`. If both `index.md` and `index.html` exist, GitHub Pages may use the wrong one.
   - Do not delete `CNAME` (if present). It holds your custom domain, historyincode.net.
   - Do not delete `_config.yml` unless you know you do not need it. It is harmless to leave.
3. Click **Add file > Upload files** and drag in `index.html` and the `images` folder (the folder keeps its name, so the picture lands at `images/ecw-sieges-map.jpg`). Write a commit message such as "New landing page" and click **Commit changes**.
4. Wait 1–2 minutes for GitHub Pages to rebuild (see the **Actions** tab), then open https://historyincode.net and refresh with Ctrl+F5 (Cmd+Shift+R on a Mac) to bypass the cache.

## Steps (command line)
```
git clone https://github.com/historyincode/historyincode.github.io.git
cd historyincode.github.io
git rm index.md            # only if it exists
cp /path/to/index.html .
mkdir -p images && cp /path/to/images/ecw-sieges-map.jpg images/
git add index.html images
git commit -m "New landing page"
git push
```

## Adding a project later
Copy the whole `<article class="g"> ... </article>` block for the Sieges Map, paste it above the "More projects coming soon" block, then change:
- the title and link,
- the description,
- the `<img src="images/...">` path and its `alt` text (save a new thumbnail in `images/`).
For a project with no picture, delete the `<figure>` element.

## Things to know
- **Fonts:** the page loads IM Fell English and Alegreya from Google Fonts. Without a connection it falls back to Georgia.
- **Changing the thumbnail:** save a new image over `images/ecw-sieges-map.jpg` (keep it about 1000 px wide). The file `index.html` needs no change unless the aspect ratio differs a lot; then update the `width`/`height` attributes on the `<img>`.
- **Caption:** edit the text inside `<figcaption>`.
- **Colours:** they are variables at the top of the `<style>` block (`--paper`, `--ink`, `--roy`, and so on), the same names as in your Sieges application stylesheet.
