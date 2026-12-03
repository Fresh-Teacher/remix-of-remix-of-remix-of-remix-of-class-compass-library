# Library search recovery

## What is included

- A checked-in selection of 12,000 canonical document pages from the pinned public catalog (76,150 eligible documents in the current snapshot).
- Real HTML at `/doc/<existing-slug>/index.html`, rather than relying on GitHub Pages' HTTP-404 application shell.
- A recovery sitemap listing exactly those selected document pages plus the existing public hubs.
- Exact `/Pdflip/<registered-page>.html` aliases, with immediate HTML redirects and canonical links. On the dynamic app these use HTTP 301. Unknown URLs remain missing rather than being redirected to the homepage.
- Search results declare `noindex, follow`. Crawling remains allowed so Google can read that directive; blocking search in robots.txt would prevent that.

## Manual production deployment

In the `Fresh-Teacher/fresh-teacher.github.io` repository, set **Settings → Pages → Source → GitHub Actions**. After copying and reviewing this workflow, open **Actions → Deploy GitHub Pages → Run workflow**, choose **recovery**, and run it on the reviewed branch. The workflow builds and validates the export before uploading only `dist/client`; a failed build cannot proceed to deployment. Choose **standard** only when you intentionally do not want the extra document pages. No push or sync triggers a deployment automatically.

For a command-line deployment, use **`bun run build:pages:recovery`** instead of `bun run build:pages`, then upload `dist/client`. The existing publishing scripts and commands are unchanged; sync preserves the target repository's existing workflows byte-for-byte. Consequently, if the target already has a deployment workflow, these workflow updates must be reviewed and copied there explicitly once rather than relying on app sync to overwrite it.

### Configure app sync

- Enter the current remix's **owner/repository** in the sync workflow's **source_repository** field, or save it as the target repository's **LOVABLE_SOURCE_REPOSITORY** Actions variable. There is no hardcoded parent-project fallback. Missing or same-repository values stop sync before any app files are copied.
- For a private source repository, add **LOVABLE_SOURCE_TOKEN** as a GitHub Actions secret with read-only contents access to that source repository. The target's normal GitHub token cannot generally read another private repository. Do not put this token in source code.
- Run sync in **dry_run** mode first; then run normally to prepare a review pull request. Merge after review and deploy separately.

### Static hosting and optional movie service

The Library reader, its 20-second timeout, failure notice, and navigation cleanup run in the browser and need no server on GitHub Pages. Local FreshFlix catalogs also work without a server. GitHub Pages does not run the app's server functions or use Lovable secrets: remote TMDB discovery/trailers require an independently deployed movie-data service. If one is already available, set the GitHub Actions variable **VITE_MOVIE_DATA_ORIGIN** to its public HTTPS origin; the server retains the TMDB secret. Otherwise leave it empty and remote shelves remain empty. Never add the TMDB key to a `VITE_*` variable or the static site.

All current media pointers use the external Assets repository. If future pointers use Lovable-hosted media, set **STANDALONE_ASSET_ORIGIN** to the current reachable app origin before exporting; stale preview defaults are not a replacement for that setting.

The recovery command stages outside the source tree, resolves media pointers, builds with two prerender workers, runs the existing output/sitemap checks, then verifies every selected document file and adds legacy aliases. It refuses missing destinations and caps the total export at 30,000 files. A complete production recovery export has not been run in the editor; its output checks must pass before deployment.

To refresh the selection after updating the pinned catalog, run `bun run catalog:seo` and review the changed inventory. Selection is deterministic and prioritizes resource catalog entries, not measured traffic; use the Search Console URL export to prioritize actual landing pages in a future pass. The long tail retains its existing reader URLs, but is not claimed as HTTP-200 static content on GitHub Pages.

## Limitations and follow-up

- Existing PDF files cannot be redirected by application routing on GitHub Pages. They still open/download normally. No HTML is written with a `.pdf` extension and no blanket PDF crawler block is added. Moving PDFs to a host supporting HTTP redirects or `Link: rel=canonical` headers is a separate hosting decision.
- The exact 142 reported 404 URLs still need the Search Console CSV export; screenshots are not a complete URL inventory.
- `ictteachersug.net/ads.txt` is on a different site and is not changed by this deployment.
- Search Console clicks and AdSense page views remain different measurements. These changes do not guarantee matching numbers, rankings, or revenue; measure after deployment and recrawling.