# scoreflix-public

The public pages for the Scoreflix iOS app, served by GitHub Pages:
`https://edvintr.github.io/scoreflix-public/` with `privacy`, `terms` and `support`.
The app links to these three (src/lib/legal-links.ts in scoreflix-native), and
App Store Connect needs the privacy and support URLs.

Plain HTML and one stylesheet, no build step. Enable Pages from the `main`
branch, root folder.

The contact address is written as `team.scoreflix{at}gmail{dot}com` so
scrapers don't pick it up.
