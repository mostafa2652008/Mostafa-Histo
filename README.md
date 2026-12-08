# HistoSpot — GitHub Pages package

This archive is arranged for deployment from the repository root.

## Publish on GitHub Pages
1. Create a new GitHub repository.
2. Extract this ZIP on your computer.
3. Upload **the contents** of the extracted folder (not the ZIP itself) to the repository root.
4. Confirm that `index.html` is directly visible at the top level beside `assets/`, `app.js`, and `data.js`.
5. Open Settings → Pages. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
6. Wait for GitHub Pages to publish, then open the URL shown in Settings → Pages.

## Important
- Do not upload only `index.html`: it needs the `assets/` folder and the JS/data files.
- Do not upload the large single-file `Histology_Practical_Trainer.html` for GitHub Pages. That file embeds images as Base64 and is much larger.
- Do not upload this ZIP as the website itself; GitHub Pages does not automatically extract ZIP archives.
- Keep the folder structure unchanged.
- This is a static website; it does not require a build command or server.
