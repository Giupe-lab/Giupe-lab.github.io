# Installation and Deployment

DocuTide is a static website. It requires no PHP, Node.js, database, environment variables, API keys or build step.

## Generic static hosting
1. Extract the archive.
2. Upload the complete `docutide` folder contents to your HTTPS web root, preserving `assets/` and `docs/`.
3. Open `/index.html`.
4. Verify that **PDF engine ready** appears.

## GitHub Pages
1. Create a dedicated public repository or a dedicated folder in an existing Pages repository.
2. Upload the contents of the `docutide` folder, preserving the folder structure.
3. If using a project repository, enable Pages from Settings → Pages and select the `main` branch and root folder.
4. Wait for the deployment to finish and open its HTTPS URL.

## PDF engine and network access
The app loads PDF-Lib 1.17.1 from jsDelivr and falls back to unpkg. An internet connection is required to fetch the engine. For self-hosting, download the official PDF-Lib 1.17.1 UMD/minified browser distribution from its upstream package, place it in `assets/vendor/pdf-lib.min.js`, update the script URL in `index.html`, and preserve the MIT notice in `THIRD-PARTY-NOTICES.md`.

## Updating
Keep relative paths intact. Replace the complete application folder when installing an update, and back up any local customizations first.