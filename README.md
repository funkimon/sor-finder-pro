# SOR Finder Pro — Website Bundle (Blank)

This folder is ready to host on GitHub Pages (or any static host).

## Files
- `index.html` — the full tool (self-contained, includes SOR dataset)
- `assets/sor_profiles_autoload.json` — default blank profiles (edit with your own)
- `assets/QuickStart_Guide.pdf` — quick guide

## GitHub Pages
1. Create a new public repo (e.g., `sor-finder-pro`).
2. Upload all files from this folder to the repo root.
3. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: *main* → Folder: */ (root)* → **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Everything runs in the browser; no backend required.
- Profiles, recents, and green highlights are stored per-browser (local storage).
- Place `assets/sor_profiles_autoload.json` alongside `index.html` to auto-import defaults once per user.
