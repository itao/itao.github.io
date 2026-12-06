# itao.github.io
Personal website.

## Blog (`blog/`)

The homepage links to `/blog/`, which lists published posts in English and Chinese.
Every post is published as a pair: `/blog/<slug>/` (English) and `/blog/<slug>/zh/`
(中文), with a language switch at the top of each page. The blog currently shows an
empty state; no article has been published yet.

Editorial workflow — drafting and review in Linear with the `blog post` label,
approval of the English draft and the Chinese translation, the hold until both are
approved and the issue is moved to Ready, the Studio's checks and PR, who approves
publication, and how to verify the live site by direct URL — is documented in
[docs/publishing.md](docs/publishing.md).

The blog guide is linked from the repository only, never from site navigation.

## Publishing the site (`.github/workflows/pages.yml`)

GitHub Pages publishes a staged artifact rather than the root of `master`. The
workflow copies the site into `_site` with `rsync`, excluding `docs/`, `.github/`,
`blog/_fixtures/`, `README.md`, `.gitignore`, and `.DS_Store`, then verifies that
`CNAME` (`taoian.com`), `.nojekyll`, and the existing public routes are present and
that the excluded paths are not. `docs/publishing.md` is therefore not served on
taoian.com.

The PR that adds a post does not change the live site by itself: after review, a
person switches the repository's Pages source to **GitHub Actions** and merges.

## Digital twin (`db1`)

`db1.html` is the public, read-only Digital Build viewer. Its local ES modules,
scene snapshot, and pinned Three.js files are in `db1/`, so it works at
`https://taoian.com/db1.html` when GitHub Pages publishes the staged site (see
above). The source converter/viewer lives in `pascal-to-threejs`; the publishable
snapshot is regenerated under `digital-twin/export/`. When updating this page,
copy its `viewer.js`, `model.js`, and `lib/` into `db1/`, refresh `db1.html`
from the export's `index.html`, and keep the three relative references in
`db1.html` pointed at `./db1/` (import map, module import, and full-page link).

The public snapshot includes the floor plan and room names. Review each new
export before pushing it to this public site.
