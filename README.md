# Code

[code.pbio.xyz](https://code.pbio.xyz/) lists software, simulations and experiments by Paul Balaji. The index is generated as plain HTML. Search, category filters, grid and list views run in the browser.

Edit the project list in `site/build.mjs` and add its preview to `site/public/art`. Run `cd site && node build.mjs`, then `python3 -m http.server 8080 --bind 127.0.0.1 --directory dist`. To publish the generated site, run `npx cf@1.1.0 deploy dist`.

Preview artwork and screenshots come from the linked projects. The Airspace Thames rendering includes map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Manrope and Space Mono are included with their SIL Open Font License notices under `site/public/fonts`.

## Browser checks

From `checks/`, run `npm ci` and `npx playwright install chromium webkit`. The checks run separately from the dependency-free static site. The Project previews workflow tests the built Code site on pull requests and pushes to main. A manual workflow run also tests all 14 live sites.

- `npm test` captures the first viewport of each project in Chromium and WebKit at 1504 × 862, 1280 × 720, 820 × 1024, 390 × 844 and 844 × 390. It checks controls, horizontal overflow, images, console exceptions and sharing metadata. Chromium also compares with committed references and runs axe on desktop and phone.
- `npm test -- hopfield lab` targets selected live sites. Before publishing, serve the built files locally and point the test at them, e.g. `npm test -- hopfield=http://127.0.0.1:8080/`. Each name in `checks/sites.mjs` accepts an origin override.
- `npm run cards -- http://127.0.0.1:8080/` exercises pointer scrubbing, filtering, keyboard focus, reduced motion and the script-free fallback on Code.
- `npm run measure -- code lab` runs three fresh Chromium contexts per site at 1366 × 768. Omit names for all sites. Each JSON line records load and first contentful paint in ms, visible resource timing transfer bytes and encoded JS bytes after 850 ms, then renderer main-thread busy percentage and animation-frame opportunities per second over 1.6 s. The second sample measures busy time at the bottom. Cross-origin timing restrictions can hide bytes. Frame callbacks do not measure GPU throughput.

The Linux runner uses a virtual display for public pages. Allonsy promotes the current OS download and uses system fonts, so it has separate Linux and macOS references. Review both sets when changing that page.

Review the full captures in `checks/results/` or the workflow artifact. The references store the mean colour of each 8 × 8 pixel tile. A run fails if over 2.5% of tiles differ by more than 56 in any colour channel. Pink marks changed areas in the diff. For an intentional change, inspect the results first, run `npm test -- --update code` for the affected project only, review the reference diff and rerun without `--update`.
