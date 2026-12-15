# Kusha Gupta | Design Portfolio

A designer portfolio styled as a cozy desktop. Folders open into the about page and each project, with draggable files, a clock, an image viewer, and a little duck that wanders the screen.

## Files

- `index.html` is the whole site (HTML, CSS, JavaScript and all images in one file).
- `reel.mp4` is the Instagram reel on the Horn OK Please page. It must sit next to `index.html`.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `portfolio`).
2. Choose **Add file → Upload files**, drag in `index.html`, `reel.mp4` and this `README.md`, then **Commit changes**. Keep all three at the top level of the repository, not inside a folder.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

If you name the repository `<your-username>.github.io`, the site is served from `https://<your-username>.github.io/` instead.

## Preview on your computer

Put the files in one folder, open a terminal there and run `python3 -m http.server 8000`, then visit http://localhost:8000. Opening `index.html` directly also works.

## Notes

- Fonts (Instrument Serif, Inter) load from Google Fonts, so the first visit needs an internet connection.
- Each window has its own address: `#about` and `#project-1` to `#project-4`. For example, `https://<your-username>.github.io/<repository-name>/#project-2` opens the See Through CV page.
- The project pages link out to live sites (the See Through CV webpage and the Genetics Garden game), which open in a new tab.
