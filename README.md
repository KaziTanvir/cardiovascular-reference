A multi-page, self-paced cardiovascular learning website. Built with HTML, CSS, vanilla JavaScript and original SVG teaching schematics. No backend, build process, external libraries, API keys, or accounts are required.

## Curriculum

16 HTML pages: overview, anatomy, physiology, heart diseases, cardiomegaly, diagnosis, chest X-ray, echocardiography, ECG/labs/MRI, formula laboratory, cases, quiz, research, study workspace, glossary and references. The 12 learning chapters are tracked independently. The formula lab includes 10 calculators, 11 fictional clinical cases and 11 quiz questions elsewhere in the course, and 25 numbered reference entries. Sources are linked from the facts they support. The 11 numbered figures are illustrative, not actual clinical images.

## Preview locally

Extract all files into one folder. Open `index.html` to read the site. For reliable shared browser storage, serve the folder over HTTP rather than opening individual files. On macOS, open Terminal, change into the extracted folder and run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` in your browser. Stop the server with Control+C.

## Host on GitHub Pages

1. Create a public repository, e.g. `your-repository`.
2. Upload **all files inside this folder** to the repository root (not a nested folder). Keep `index.html`, `styles.css`, `app.js`, `search-index.js`, and all other HTML pages together. Include `.nojekyll` if using Git; no build is necessary.
3. Go to repository **Settings > Pages**. Under Build and deployment, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then Save.
5. Open the deployment URL shown in Settings > Pages, typically `https://YOUR-USERNAME.github.io/your-repository/`.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## CRUD and local data

In `workspace.html`, create, read, edit and delete study notes, fictional cases and questions. Records are saved in browser localStorage under the `cardio-academy-v1-` prefix. The same origin shares course progress, theme, last quiz score, and study records. Export/import backs up study records only, not course progress or quiz scores. Import merges records by ID after confirmation. Deletion is permanent unless backed up. There is no authentication, cloud database, synchronization, user management, or shared editing. Private browsing, clearing site data, different origins, browser settings and device changes can affect persistence. GitHub Pages is a public static host, not a protected medical record service. Never enter identifiable patient data, actual medical reports, or confidential information. User records are rendered as text rather than executable HTML.

## Clinical boundaries

Educational material, not medical advice. Use fictional measurements. Reference intervals depend on modality, technique and the reporting laboratory. Chest radiography does not establish structural enlargement or heart failure on its own. Original teaching figures are schematic. The site is not a diagnostic device and has not been clinically validated.

## Files

`index.html` and 15 other HTML pages, `styles.css` (shared styling), `app.js` (dynamic behavior and CRUD), `search-index.js` (searchable course content), and `.nojekyll` (static hosting marker). All relative links support project-site hosting. If editing course content, regenerate or update `search-index.js` to keep search synchronized.

## Verification

Static links and anchors checked. JavaScript syntax checked. Isolated Chromium previews checked for desktop/mobile layouts, calculators, search, quiz scoring, progress/theme state and all four CRUD operations plus backup import/export. Normal local HTTP/file navigation was blocked in the build environment, so browser state was simulated with a storage adapter in the isolated test. Deployment and real localStorage persistence on the final GitHub origin remain to be tested by opening the published site.


Live website: https://kazitanvir.github.io/cardiovascular-reference/

