# Anshi, my 2027 ♡

An interactive New Year card from Banpreet to Anshi Srivastava. Built with plain HTML, CSS and JavaScript — no frameworks, dependencies, accounts, or server.

## Preview locally

Open `index.html` in a modern browser. Or, from this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish on GitHub Pages

1. On GitHub, create a new repository called `anshi-2027`. For free GitHub Pages hosting, use a public repository.
2. Extract the downloaded ZIP. Upload the **contents** of this folder (not the ZIP itself) to the root of the repository. Make sure `index.html` appears at the root.
3. Go to repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, then `main` and `/ (root)`. Save.
5. Once GitHub Pages reports deployment success, visit `https://YOUR-USERNAME.github.io/anshi-2027/`.

Alternatively, in your own local clone or extracted folder, run:

```bash
git init
git add .
git commit -m "Create New Year surprise for Anshi"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/anshi-2027.git
git push -u origin main
```

Create the GitHub repository first (without an initial README when using these commands). Replace YOUR-USERNAME with your actual username, then enable Pages as described above.

## Personalize your card

- **Messages:** edit the text in `index.html`; each section is labeled `data-scene`. The three wishes and memory captions also have JavaScript message arrays.
- **Photos:** place your own three images inside the `assets/` folder. In the script near the bottom of `index.html`, update `memoryPhotos` with paths such as `assets/photo1.jpg`, `assets/photo2.jpg`, and `assets/photo3.jpg`. The illustrated cards remain when the paths are empty or cannot load.
- **Colors:** edit the CSS custom properties near the top.
- **Privacy:** GitHub Pages sites on a public repository are public, including the source code and any photos you upload. Do not upload private images or messages you do not want openly accessible.

## Files

- `index.html` — complete interactive card, styles and scripts.
- `.nojekyll` — serves the static files without Jekyll.
- `.gitignore` — excludes common local-only files.
- `assets/` — optional personal photos.

No music is bundled. All animations and visual effects are generated locally by the page.
