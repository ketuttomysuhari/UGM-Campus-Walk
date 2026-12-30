# Universiti Geomatika Malaysia — Campus Walk

GitHub Pages-ready export of the published site, version 6.
Source commit: 9af9402a9a8d4861f2d5949aa8ef2c6bc8c2bd46.

## Deploy
1. Extract this ZIP.
2. Upload every extracted file and folder to the root of your repository (keep the lib/ directory structure intact).
3. In the repository, open Settings, Pages, choose Deploy from a branch, main, / (root), and Save.
4. Open the URL shown in Pages after deployment. There is no build step.

The web application source is game.js, index.html, ui.css and academy.css.
The GLB files include the avatars and animations. The lib directory contains Three.js and associated loaders.
Use a web server when testing locally, for example python -m http.server 8000 from this folder.

The campus geometry and classroom layout are visual approximations, not survey-verified records. Classroom dialogue is scripted. The application uses browser speech synthesis when available.
OpenStreetMap attribution and other asset credits are in the game settings. Third-party library license files are in lib/. Before making the repository public, verify that you have permission to redistribute all character assets, particularly the Joko and Maya assets from your existing project.
