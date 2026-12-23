# Kaleem Ahmed Azad — personal site

Plain static site, no build step. Pages: `index.html` (home), `professional.html`, `sports.html`, `education.html`, `gallery.html`, `contact.html`, all sharing `style.css`. Upload all of them together.

## Add photos

Put images in `assets/photos/` with these names:

- `portrait.jpg` — main photo at the top (portrait, about 4:5, e.g. 1200×1500)
- `photo1.jpg` … `photo6.jpg` — gallery (landscape, about 4:3, e.g. 1600×1200)

Until a file exists, a dashed placeholder shows in its place. To use other names or .png files, edit the `src` values in `index.html`. Keep images under ~500 KB each so the page loads fast.

## Edit before publishing

- Email and social links are set in the Contact section
- Have Kaleem check the dates and wording, especially the About text

## Deploy on GitHub Pages

1. Create a repo named `USERNAME.github.io` (site at `https://USERNAME.github.io`), or any name (site at `https://USERNAME.github.io/REPO`).
2. Push these files to `main`:
   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)** → Save.
4. Live in a minute or two. A custom domain can be added on the same Pages screen.
