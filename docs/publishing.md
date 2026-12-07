# Blog publishing workflow

This guide is repository documentation for the author, the reviewer, and Tiny
Tech Studio. It is not part of the public website. GitHub Pages publishes a
staged artifact that excludes `docs/`, `.github/`, repository metadata, and
unpublished fixtures, so this file is not reachable at
`https://taoian.com/docs/publishing.md`.

The author drafts and reviews copy in Linear. The author never runs Git, opens
a pull request, merges, or deploys. Tiny Tech Studio does the repository work
and opens the pull request. A person makes the publication decision.

## Roles

- **Author** — writes and reviews the English copy and the Chinese translation
  in Linear. Confirms the final text and records approval in the issue.
- **Reviewer / publisher** — approves the English draft, reviews the Chinese
  translation, moves the Linear issue to **Ready** when both versions are
  approved, and approves and merges the pull request. The same person may hold
  both roles on a small team, but each approval is recorded separately.
- **Tiny Tech Studio** — handles branches, files, checks, commits, and pull
  requests. It does not approve copy, approve publication, merge, or deploy.

## Linear issue workflow

1. **Create the issue and apply the `blog post` label.** The label starts the
   editorial workflow. It does not publish anything by itself.
2. **Draft and approve the English version.** The author writes the English
   draft in the Linear issue. A reviewer approves that exact draft in Linear
   and records the approver, date, and approved revision/text in the issue.
3. **Translate and review the Chinese version.** The author or translator adds
   the Chinese translation to the same issue. A Chinese-reading reviewer checks
   the translation against the approved English version, and the author
   confirms the result. Record the reviewer, date, and approved revision/text.
4. **Hold publication until both versions are approved.** English approval
   alone is not enough. Chinese review alone is not enough. If either version
   changes after approval, that version returns to review and the issue is no
   longer ready.
5. **Move the issue to Ready.** Only after both versions are approved does the
   reviewer move the issue to **Ready**. Moving to Ready is the content gate
   that authorizes Studio repository work for publication.

An issue with the `blog post` label is not publishable while it is in draft,
in review, blocked, or waiting for either language. Studio must not open a
public-ready pull request from a draft that has not reached Ready.

## Studio checks and pull requests

When the issue is Ready, Tiny Tech Studio:

1. Creates a branch from the current `master` revision and records the base
   revision.
2. Adds the approved English and Chinese post views using the paired structure
   below. Only copy approved in Linear is committed.
3. Runs the repository checks: HTML validity, internal links and language
   switch links, light/dark and English/Chinese states, keyboard navigation at
   narrow and wide widths, no link to repository-only docs, and no credentials
   or private draft material in the diff.
4. Confirms that `CNAME` is still `taoian.com`, `.nojekyll` still exists, and
   existing public routes are untouched.
5. Opens a pull request against `master` and links it in the Linear issue. The
   Studio run record is also linked from both the issue and the pull request.

The pull request description must record:

- the Linear issue identifier and URL;
- the Studio run record identifier and URL;
- the base revision and the exact head commit SHA being reviewed;
- the decisions made (including any copy or layout changes requested in
  review);
- the checks performed and their outcomes;
- the English draft approval and the Chinese translation review, with links to
  the Linear comments or revisions;
- the date and reviewer who moved the issue to Ready;
- the planned public URLs and the direct-URL verification steps.

The issue, Studio run record, and pull request must cross-reference each other.
The public pull request must contain no credentials, tokens, Linear API keys,
private drafts, unpublished copy, or other secrets. Copy that is not approved
for publication stays in Linear, not in the repository or the PR.

## Where publication is approved

Publication has two separate approvals:

1. **Content approval in Linear** — the English draft is approved, the Chinese
   translation is reviewed, and the reviewer moves the issue to **Ready**.
2. **Repository publication approval in GitHub** — a person with write access
   reviews the Studio pull request, confirms the Linear issue is Ready and both
   approvals are recorded, approves the pull request, and merges it.

Tiny Tech Studio never merges or deploys. The repository owner also performs
the one-time Pages source change: in **Settings → Pages → Build and
deployment**, set **Source** to **GitHub Actions**. The pull request itself
does not change the live Pages source; the workflow deploys only after a person
merges to `master`. A merge to `master` runs
`.github/workflows/pages.yml`, stages the public site, uploads the Pages
artifact, and deploys it.

## Paired post structure

Every published post is a pair: an English view and its Chinese translation.
Use this repository layout for the first real article and later posts:

```text
blog/
  <slug>/
    index.html      # English view
    zh/
      index.html    # Chinese translation view
```

Both pages must:

- use reciprocal language links: English at `/blog/<slug>/` links to
  `/blog/<slug>/zh/`, and the Chinese page links back to `/blog/<slug>/`;
- include `<link rel="alternate" hreflang="en" href="/blog/<slug>/">` and
  `<link rel="alternate" hreflang="zh-Hans" href="/blog/<slug>/zh/">`;
- use the site's existing theme bootstrap, fonts, `assets/css/style.css`,
  light/dark control, and Blog / 博客 and Home / 首页 navigation;
- set `lang="en"` on the English page and `lang="zh-Hans"` on the Chinese page;
- contain only copy approved in Linear, with the same publication date and
  matching structure.

When the pair is published, add the post to `/blog/` in both the English and
Chinese states. Do not publish one language on its own. Do not add a post card
for a draft, fixture, or unreviewed translation.

The blog index currently shows the English and Chinese empty states. The first
real article is intentionally out of scope for this change.

## Unpublished test fixture

The repository contains a paired-post fixture that demonstrates the language
switch:

```text
blog/_fixtures/paired-post/index.html      # English fixture view
blog/_fixtures/paired-post/zh/index.html   # Chinese fixture view
```

The fixture uses placeholder copy, carries `noindex, nofollow`, is not linked
from `/blog/`, and is excluded from the Pages artifact by
`.github/workflows/pages.yml`. It is a test fixture, not an article.

After deployment, neither fixture view should be reachable by direct URL:

- `https://taoian.com/blog/_fixtures/paired-post/` → 404
- `https://taoian.com/blog/_fixtures/paired-post/zh/` → 404

## Repository-only files and the staged artifact

The workflow stages the site into `_site/` with `rsync` and excludes:

- `docs/` — repository documentation, including this guide;
- `.github/` — workflows and repository automation;
- `README.md` and `.gitignore` — repository metadata;
- `blog/_fixtures/` — unpublished test fixtures.

It preserves `CNAME` (`taoian.com`), `.nojekyll`, and every existing public
route (`/`, `/db1.html`, `/bedtime/`, `/doors/`, `/kraken2026/`,
`/physio1.html`, `/ssdc1025/`, `/ssvc10-25/`, `/ssvc1025/`, `/ssvc1108/`, and
their assets). The build fails if `docs/`, `.github/`, `README.md`,
`.gitignore`, or `blog/_fixtures/` end up in `_site/`.

## Verify the live site by direct URL

After the workflow deploys a merge to `master`, verify from a browser and from
a terminal. Use direct URLs rather than only clicking through the site:

```sh
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/docs/publishing.md
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/_fixtures/paired-post/
```

Expected results:

- `/` and `/blog/` return `200`; the homepage links to `/blog/`, and the blog
  links home.
- `/blog/` shows the English or Chinese empty state matching the language
  control, in both light and dark themes.
- `/docs/publishing.md` returns `404`, and `/docs/` is not served.
- Both `/blog/_fixtures/paired-post/` views return `404`.
- Existing routes such as `/db1.html`, `/doors/`, `/kraken2026/`, and
  `/physio1.html` still return `200`.

Record the deployed revision, the direct-URL results, and the verifier in the
Linear issue, Studio run record, and pull request. If a check fails, do not
edit the live artifact by hand; return the issue to review, fix the source, and
repeat the workflow.
