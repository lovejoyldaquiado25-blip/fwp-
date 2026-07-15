# Deploying to Render / GitHub Pages (Flat, No Subfolders)

All files — HTML, CSS, JS, and every image/PDF — sit **flat at the repo root**, matching how GitHub's drag-and-drop upload actually stored your files last time (it does not preserve nested folders like `assets/`).

## Deploy steps
1. Delete everything currently in your `lj` repo.
2. Drag **all files from this package** into the repo root in one upload (GitHub → Add file → Upload files). Do not create an `assets` folder — they must all sit next to `index.html`.
3. Commit.
4. GitHub Pages / Render will rebuild automatically. Hard-refresh the live URL after ~1 minute.

## Why this fixes it
Your HTML previously referenced images as `assets/logo-light.png`, but your repo has no `assets` subfolder — every file landed at root. That path mismatch is exactly why images 404'd. This package removes the `assets/` prefix everywhere (HTML `src`/`href`, CSS `url()`, and the JS resume-download script) so every reference now matches a same-level filename.

## Files (33 assets + 7 pages + 2 stylesheets + 4 scripts = 46 files, all flat)
No folders. Everything referenced by filename only.
