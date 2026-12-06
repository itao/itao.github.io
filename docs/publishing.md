# Publishing a blog post

The blog at `/blog/` publishes every post twice: an English page and its Chinese
translation. Copy is written and reviewed in Linear; Tiny Tech Studio does all the
repository work. **The author never runs Git and never edits the repository.**

This guide covers the whole loop: the `blog post` label, English draft approval,
Chinese translation review, the hold until both versions are approved and the issue
is moved to **Ready**, what the Studio checks and opens, who approves publication,
and how to verify the live site by direct URL.

- Repository: `taoian/itao.github.io` (public site `https://taoian.com`)
- Linear label: `blog post`
- Deploy workflow: [`.github/workflows/pages.yml`](../.github/workflows/pages.yml)
- Follow-up: TAO-42 tracks automated staged-artifact verification for CI. Until that
  lands, a reviewer inspects the staged output by hand (see
  [Studio checks](#studio-checks)).

---

## 1. Roles

| Role | Person | Does | Never does |
| --- | --- | --- | --- |
| Author | Site owner | Drafts English in Linear, writes the Chinese translation, answers review questions | Runs Git, edits files, merges, deploys |
| Reviewer | Second reader (native Chinese reader for the translation pass) | Approves the English draft, reviews the Chinese translation, moves the issue to **Ready** | Pushes unreviewed copy to the repo |
| Studio | Tiny Tech Studio | Creates the branch and files, runs checks, opens the PR, records the run | Merges, deploys, handles credentials, publishes unapproved copy |

A person — not the Studio — approves publication. See
[Where a person approves publication](#6-what-the-studio-does-and-where-a-person-approves-publication).

---

## 2. Linear conventions

Every post is one Linear issue that carries the label **`blog post`** plus:

- **English draft** — title, body, and the one-line summary shown on the blog index.
- **Chinese translation** — title, body, and summary.
- **Metadata** — desired publish date and the URL slug (lowercase words, hyphenated).
- **Approvals** — short comments that say *English draft approved* and
  *Chinese translation approved*, each with the date and the approver's name.

Drafts live in Linear, not in the public repository. The repository only ever
receives copy that both reviewers have already approved, so a public PR never
contains unpublished drafts.

Issue states:

```
Backlog → Drafting → In review → Ready → (Studio PR) → Done
```

`Ready` is a gate, not a hint: it means both language versions are approved and the
copy is final apart from typos.

---

## 3. Drafting and the English approval

1. The author opens an issue with the `blog post` label and moves it to **Drafting**.
2. The author writes the English post in the issue description: headline, summary,
   body in Markdown, and a note of the intended slug and date.
3. The author moves the issue to **In review** when the English copy is ready.
4. The reviewer reads for structure, accuracy, and tone, requests changes as
   comments, and finally comments **English draft approved**.

Nothing moves to the repository until step 4 has happened.

---

## 4. Chinese translation and its review

1. Only after the English approval does the author write the Chinese version — a
   translation of the approved English text, not of an earlier draft.
2. The translation keeps the same section order, heading count, and link targets as
   the English page, so the two pages stay parallel.
3. A native Chinese reader reviews the translation against the approved English and
   checks:
   - same meaning, no added or dropped claims;
   - natural phrasing and consistent terminology, not word-for-word transcription;
   - numbers, dates, names, and product names match the English;
   - links point at the same destinations as in the English version;
   - the Chinese title and summary read well as standalone copy for the index page.
4. The reviewer comments **Chinese translation approved**.

---

## 5. Hold publication until both versions are approved

**Hold rule:** the Studio does not open a branch, and nothing is published, until

1. the English draft is approved **and**
2. the Chinese translation is approved **and**
3. the reviewer has moved the issue to **Ready**.

One approved language is not enough. If the translation is still in review, the
English page waits; there is no "English first, Chinese later" launch. If copy changes
after either approval, that approval is void — the changed text goes back through
review, and the issue returns to **In review** until it is approved again and moved to
**Ready**.

When the issue reaches **Ready**, the Studio starts the repository work below.

---

## 6. What the Studio does, and where a person approves publication

The Studio, prompted by a **Ready** issue:

1. Creates a branch (`blog/<slug>`) — never commits to `master` directly.
2. Adds the two pages using the structure in
   [Post structure](#7-post-structure-paired-english-and-chinese).
3. Adds the entry to the blog index and removes the empty state if this is the first
   post (see [Blog index entry](#8-blog-index-entry)).
4. Runs the Studio checks listed below.
5. Opens a pull request whose body cross-references the issue, the Studio run record,
   the decisions taken, the checks run, and the exact revision (base commit and head
   commit SHA). See [Records and cross-references](#12-records-and-cross-references).

The Studio stops there: **it does not merge and does not deploy.**

A person approves publication in two places:

1. **In the pull request** — a human review of the diff, then **Merge**. Merging to
   `master` is the publication decision.
2. **In the deployment** — the `deploy` job in
   [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) runs in the
   `github-pages` environment. If that environment has required reviewers, approving
   the deployment is the final go; if not, the merge already triggered it.

Before the first deploy, a person changes the repository's Pages source from
*Deploy from a branch (root of `master`)* to **GitHub Actions**, so the workflow's
staged artifact is what gets served.

### Studio checks

The Studio records the result of each check in the PR and in the run record:

- HTML in `index.html`, `blog/index.html`, and both post pages parses.
- The homepage links to `/blog/` and the blog links home (`/`); both use the existing
  `lang-en` / `lang-zh` spans and `data-theme` / `data-lang` attributes.
- The English page links to the Chinese page and the Chinese page links back, using
  relative URLs that resolve from either location.
- The title, summary, and section count match between the two language versions.
- The blog index entry links only to approved, published pages.
- Nothing in the diff is a credential, token, or private draft.
- The staged artifact contains `CNAME`, `.nojekyll`, and every existing public route,
  and contains no `docs/`, `.github/`, `README.md`, or `blog/_fixtures/`.
- Test fixtures stay unpublished (see [Fixtures](#9-fixtures-are-never-published)).

Credentials: the workflow uses the built-in `GITHUB_TOKEN` that GitHub Actions supplies.
No secrets are added to the repository, the PR, or the issue, and the staged site is
built from public files only.

---

## 7. Post structure (paired English and Chinese)

Every post is a pair of pages that live side by side:

```
blog/<slug>/index.html      English (canonical, hreflang="en")
blog/<slug>/zh/index.html   中文 (hreflang="zh-Hans")
```

That yields two stable URLs:

- `https://taoian.com/blog/<slug>/` — English
- `https://taoian.com/blog/<slug>/zh/` — Chinese

Each page:

- sets `<html lang="en">` / `<html lang="zh-Hans">` and the matching
  `data-theme="light" data-lang="en"` / `data-lang="zh"` attributes, so the site's
  light/dark and CJK typography rules apply;
- loads `../assets/css/style.css` (`../../../../assets/css/style.css` from the `zh/`
  page) and the same Google Fonts link as the rest of the site;
- restores the stored theme in a small inline script, exactly like `index.html`;
- carries a language switch at the top of the article:

  ```html
  <div class="post-lang-links">
    <span class="post-meta">English</span>
    <a href="zh/" hreflang="zh-Hans" lang="zh-Hans">阅读中文版</a>
  </div>
  ```

  and in `zh/index.html`:

  ```html
  <div class="post-lang-links">
    <span class="post-meta">中文</span>
    <a href="../" hreflang="en" lang="en">Read in English</a>
  </div>
  ```

- wraps the body in `<article class="post">` with `<header class="post-header">` for the
  title and date and `<div class="content post-body">` for prose, reusing the existing
  `.content` typography;
- links the sibling language with `rel="alternate"` `<link>` tags in `<head>`:

  ```html
  <link rel="alternate" hreflang="en" href="https://taoian.com/blog/<slug>/" />
  <link rel="alternate" hreflang="zh-Hans" href="https://taoian.com/blog/<slug>/zh/" />
  ```

The two pages are one publication unit: the pair goes live together, and switching
between the views is by URL, so each language has a shareable address.

A worked example of this structure — same classes, same switch links, same relative
paths — is the unpublished fixture in `blog/_fixtures/paired-post/`.

---

## 8. Blog index entry

`blog/index.html` lists published pairs. Replace the empty state with a list once the
first post is live, one `<li>` per post:

```html
<ul>
  <li>
    <a href="/blog/<slug>/">
      <span class="lang-en">English title</span>
      <span class="lang-zh">中文标题</span>
    </a>
    <span class="post-summary">
      <span class="lang-en">One-line English summary.</span>
      <span class="lang-zh">中文摘要。</span>
    </span>
  </li>
</ul>
```

The index links to the English URL; readers switch languages inside the post. Never
list a post whose pair is incomplete or unapproved.

---

## 9. Fixtures are never published

`blog/_fixtures/` holds unpublished test pages, currently
`blog/_fixtures/paired-post/` with English and Chinese views, used to demonstrate that
the pair structure and the language switch work. They set
`<meta name="robots" content="noindex, nofollow">` and carry a visible
*not published* banner.

They are not reachable on the public site: the deploy workflow stages the site with
`rsync` and excludes `blog/_fixtures/`, and the staging step fails if that directory
reaches `_site/`. The fixture is also absent from `blog/index.html`, so no sample
article appears to visitors.

---

## 10. What is public, and what is not

The workflow publishes a staged artifact rather than the repository root. Staging
copies the site with `rsync` and excludes:

| Excluded | Why |
| --- | --- |
| `docs/` | Repository documentation, including this guide |
| `.github/` | Workflows and automation |
| `blog/_fixtures/` | Unpublished test pages |
| `README.md`, `.gitignore`, `.DS_Store` | Repository-only files |

It keeps `CNAME` (`taoian.com`) and `.nojekyll`, and it keeps every existing public
route: `/`, `/blog/`, `/assets/`, `/bedtime/`, `/db1.html`, `/db1/`, `/doors/`,
`/kraken2026/`, `/physio1.html`, `/physio1-sw.js`, `/physio1.webmanifest`,
`/physio1-assets/`, `/ssdc1025/`, `/ssvc10-25/`, `/ssvc1025/`, `/ssvc1108/`.

Because `docs/` is excluded, `https://taoian.com/docs/publishing.md` must return **404**.
This guide is linked from the repository [README](../README.md) and from the
repository only — never from site navigation.

---

## 11. Verifying the live site by direct URL

After the deployment finishes (Actions → *Deploy public site to GitHub Pages* → the
`deploy` job), verify by direct URL rather than by clicking through:

```sh
# The blog exists and returns 200.
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/

# The new post pair resolves in both languages.
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/<slug>/
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/<slug>/zh/

# Repository documentation is not served.
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/docs/publishing.md   # expect 404

# Existing routes still load.
for path in / /bedtime/ /db1.html /doors/ /kraken2026/ /physio1.html /ssdc1025/ /ssvc10-25/ /ssvc1025/ /ssvc1108/; do
  printf '%s ' "$path"
  curl -sS -o /dev/null -w '%{http_code}\n' "https://taoian.com$path"
done

# Fixtures are not reachable.
curl -sS -o /dev/null -w '%{http_code}\n' https://taoian.com/blog/_fixtures/paired-post/   # expect 404
```

Then, in a private window on a phone-sized and a desktop-sized viewport:

1. Open `/` — the homepage links to **Blog / 博客**; open `/blog/` and confirm the
   **Home / 首页** link returns home.
2. Toggle the language control on both pages: the English and Chinese empty state,
   navigation labels, and titles swap, and the CJK typography applies.
3. Toggle light/dark on both pages: no unreadable text, and the toggles' icons swap.
4. Tab through the pages: the nav links, toggles, and in-post language switch all take
   a visible focus outline and activate with Enter.
5. Confirm the fixture URLs above return 404 and no sample article is listed on
   `/blog/`.

Record the results — with the deployed revision SHA and the URLs checked — in the
issue, the run record, and the PR.

---

## 12. Records and cross-references

The Linear issue, the Studio run record, and the pull request are one paper trail.
Each one links the other two and records:

- the issue key and title, plus the label `blog post`;
- the decisions taken (copy approved, translation approved, reviewer moved the issue
  to Ready) with who decided and when;
- the checks that were run and their results;
- the **exact revision**: the base commit SHA reviewed, the head commit SHA merged,
  and the deployment that published it;
- the approver of the deployment, if the `github-pages` environment requires
  reviewers.

The PR body and comments contain only approved copy, check results, and links. They
never contain credentials, tokens, or private drafts.

---

## 13. Rollback

To unpublish a post, the Studio opens a revert PR that removes the pair and its index
entry; a person reviews and merges it, and the workflow redeploys from the reverted
`master`. To rebuild a known-good revision, open the earlier run in the Actions tab
and choose *Re-run all jobs*. Then re-check the direct URLs in
[Verifying the live site](#11-verifying-the-live-site-by-direct-url).
