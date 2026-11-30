# FaB Life Counter

A two-player life counter for Flesh and Blood with a life log, a d6 and a random number generator. It runs in the browser and installs on a phone like an app. It works offline after the first visit.

## Files

Keep all of these together in the top level of the site (no subfolders):

- `index.html` is the app.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` make it installable.
- `sw.js` makes it work offline.
- `bigshoulders-800.woff2` and `barlow-*.woff2` are the fonts.
- `.gitlab-ci.yml` is only for GitLab Pages. GitHub Pages ignores it.

## Publish on GitHub Pages

1. Create a new public repository on github.com, for example `fab-life-counter`.
2. Choose "uploading an existing file", then drag in every file from this folder. Commit.
3. Open Settings, then Pages. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main`, folder `/ (root)`, and Save.
4. Wait a minute or two. The page shows your link, which looks like `https://YOURNAME.github.io/fab-life-counter/`.

## Publish on GitLab Pages

1. Create a new public project on gitlab.com.
2. Upload every file from this folder, including `.gitlab-ci.yml`, to the default branch.
3. A pipeline runs by itself. When it finishes, open Deploy, then Pages to find your link.
4. If the link asks for a sign-in, open Settings, then General, then Visibility and set Pages to "Everyone".

## Install on a phone

- **iPhone (Safari):** open the link, tap Share, then "Add to Home Screen".
- **Android (Chrome):** open the link, tap the menu, then "Install app" or "Add to Home screen".

Open the app once while online. After that it works without a connection.

## Updating

Replace the changed files in the repository and commit. Phones pick up the new version the next time the app is opened online. It can take two launches to show. If you add or rename files, change `CACHE_NAME` in `sw.js` (for example to `fab-life-v2`) and list the new files in `FILES`.
