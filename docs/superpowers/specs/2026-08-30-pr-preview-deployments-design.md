# PR Preview Deployments

**Date:** 2026-08-30
**Status:** Approved, pending implementation
**Repo:** `thiagocruzrj/thiagocruzrj.github.io` (Jekyll 4.4.1, "LivingCloud")

## Problem

Changes to the blog — new posts in `_posts`, layout or Sass edits — can only be
reviewed as a raw diff or by building locally. There is no way to open a pull
request and browse the resulting site as it would actually look.

GitHub Pages cannot serve this itself. The repo's Pages `build_type` is
`workflow`, so the site is served from the Actions artifact and exactly one
version exists at a time. Per-PR previews need a second hosting target.

## Goals

- Every pull request gets a navigable, publicly reachable rendering of the site
  built from that PR's head commit.
- The URL is stable for the life of the PR and is posted as a comment on it.
- Pushing new commits to the PR updates that same preview.
- Production deployment is entirely unaffected.

## Non-goals

- Moving production off GitHub Pages.
- Previews for pull requests opened from forks (see Security).
- Deleting Cloudflare deployments when a PR closes.
- Skipping builds when a PR touches only non-site files (e.g. `README.md`).

## Architecture

A new workflow, `.github/workflows/pr-preview.yml`, runs on `pull_request`
(`opened`, `synchronize`, `reopened`). The existing `.github/workflows/jekyll.yml`
is not modified.

```
PR event
  → actions/checkout@v4            (refs/pull/N/merge, an ephemeral merge commit)
  → ruby/setup-ruby@v1             (ruby 3.2, bundler-cache: true)
  → bundle exec jekyll build       (JEKYLL_ENV=preview)
  → cloudflare/wrangler-action@v3  (pages deploy _site --branch=pr-<N>)
  → actions/github-script@v7       (create or update the PR comment)
```

Cloudflare Pages is used in **Direct Upload** mode: it hosts the artifact and
never builds or reads the repository. The build runs in GitHub Actions using
steps identical to the production workflow except for the `--baseurl` flag:
production passes `--baseurl "${{ steps.pages.outputs.base_path }}"` and the
preview build does not. `base_path` is empty for this user/organization root
site (`thiagocruzrj.github.io`), so the two builds are equivalent today. If the
site ever moves to a project subpath, the preview build will need that flag
added too.

### Why Actions builds rather than Cloudflare

`_plugins/` contains three custom Ruby plugins, two of which
(`ruby_3_4_compatibility.rb`, `taint_compat.rb`) patch around Ruby version
behaviour. Building in Actions pins Ruby to 3.2, matching production exactly.
Cloudflare's build image chooses its own Ruby version, which would let previews
and production diverge on precisely the axis those shims exist to manage. Direct
Upload also means Cloudflare is granted no access to the repository.

## Preview URL scheme

Deploying with `--branch=pr-<N>` produces a stable branch alias:

```
https://pr-<N>.livingcloud-blog.pages.dev
```

Cloudflare also mints a unique per-deployment URL, but the comment links the
alias so it stays correct as commits are pushed. Cloudflare Pages project name:
`livingcloud-blog`.

**Implementation note:** `cloudflare/wrangler-action@v3` exposes both
`deployment-url` and `pages-deployment-alias-url` as step outputs. The comment
must use the alias output. If that output proves unavailable in the pinned
action version, construct the alias as
`https://pr-${{ github.event.number }}.livingcloud-blog.pages.dev` rather than
falling back to the per-deployment URL, which would go stale on the next push.

## Source changes

Both are driven by `JEKYLL_ENV=preview` and are the only edits to site source.

### 1. Guard Disqus (`_layouts/post.html`)

Currently line 95 loads comments whenever `site.disqus-identifier` is non-empty.
On a preview, Disqus keys threads by page URL, so previews would create junk
threads under `pages.dev` addresses in the production Disqus shortname.

Change the condition to also require `jekyll.environment == "production"`.

### 2. Add `noindex` on non-production builds (`_includes/head.html`)

Preview sites are publicly reachable. Emit
`<meta name="robots" content="noindex, nofollow">` when
`jekyll.environment != "production"` so previews are not indexed and cannot
compete with the real site in search results.

### 3. Exclude `docs/` from the build (`_config.yml`)

`_config.yml` currently has no `exclude:` key. Jekyll copies unrecognised
top-level directories into `_site`, so this spec directory would be published at
`https://thiagocruzrj.github.io/docs/superpowers/specs/`.

**Critical detail:** Jekyll's `exclude:` key *unions* with its built-in default
list (`DEFAULT_EXCLUDES`), it does not replace it — see `add_default_excludes`
in `lib/jekyll/configuration.rb`, which always concats the defaults onto
whatever `exclude:` is configured (including the empty array `DEFAULTS` ships
when the key is absent). The original version of this paragraph asserted the
opposite and reasoned from production 404s on `/Gemfile`, `/vendor/bundle/`,
and `/.sass-cache/` as evidence for replace semantics — that reasoning was
wrong. `_config.yml` had no `exclude:` key at all at the time those checks were
made, so those 404s are exactly what union semantics predicts (the built-in
defaults applying on their own) and cannot distinguish union from replace
either way. They in fact demonstrate union semantics, not replace. Restating
the defaults below remains correct practice, but for documentation, not
protection: adding a bare `exclude: [docs]` would still exclude `Gemfile` and
the vendored gem tree, since Jekyll unions in `DEFAULT_EXCLUDES` regardless. It
would not, however, exclude `node_modules` (no trailing slash on the list
below), which is not one of Jekyll's own defaults.

The defaults must therefore be restated explicitly:

```yaml
exclude:
  - .sass-cache
  - .jekyll-cache
  - gemfiles
  - Gemfile
  - Gemfile.lock
  - node_modules
  - vendor/bundle/
  - vendor/cache/
  - vendor/gems/
  - vendor/ruby/
  - docs/
```

## Prerequisites

The user has a Cloudflare account but no Pages project.

1. Create the project once (Direct Upload):
   `wrangler pages project create livingcloud-blog --production-branch main`
2. Create an API token scoped to **Account → Cloudflare Pages → Edit**. No other
   permission is required.
3. Add two repository secrets: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.

## Security

The trigger is `pull_request`, deliberately not `pull_request_target`. Under
`pull_request`, secrets are not exposed to workflow runs originating from forks,
so a fork PR fails the deploy step instead of handing a Cloudflare token to
untrusted code. Fork PRs therefore get no preview — an accepted limitation for a
single-author blog.

Workflow permissions are scoped to `contents: read` and `pull-requests: write`.

Concurrency is `group: preview-${{ github.event.number }}` with
`cancel-in-progress: true`, so rapid pushes to a PR do not race each other onto
the same alias.

## Error handling

| Failure | Behaviour |
| --- | --- |
| Jekyll build fails | Job fails, check is red, no comment posted |
| Wrangler deploy fails | Job fails loudly; no stale success comment |
| Comment step fails | Deploy still succeeded; URL recoverable from the job log |
| Fork PR | Deploy step fails on missing secrets; documented, not silently skipped |

The comment step finds an existing bot comment on the PR and updates it in
place, so repeated pushes do not spam the thread.

## Verification

**Constraint:** the development machine has Ruby 4.0.6 and Bundler at
`C:\Ruby40-x64\bin` (absent from Git Bash's PATH, so it must be invoked by full
path or with the directory prepended). Production builds on Ruby 3.2, so a local
build is **one major version ahead** of production and is not authoritative for
parity — it is exactly the divergence that `_plugins/ruby_3_4_compatibility.rb`
and `taint_compat.rb` were written to absorb, and on Ruby 4.0 both shims
activate. Whether `bundle install` even succeeds is unverified; `nokogiri`
(via `jekyll-toc`) may lack a precompiled Windows gem for Ruby 4.0.

Local builds are therefore useful for the Liquid- and config-level checks below
(steps 1 and 2), which are Ruby-version-independent, but CI remains the source
of truth for anything about how production renders. The preview workflow is
self-verifying either way: its own pull request is the first end-to-end test.

1. **In CI, on the feature PR:** the preview build is the first proof the
   workflow runs at all. Check the deployed preview for the `noindex` meta tag
   and confirm no Disqus thread container is present on a post page.
2. **In CI, on the feature PR:** confirm the preview does *not* serve
   `/docs/superpowers/specs/`, and that `/Gemfile` and `/vendor/bundle/` are
   still 404 — this validates the rewritten `exclude` list before it reaches
   production.
3. **End-to-end navigation:** on the same preview, check the home page, a post
   page, a paginated page (`/page/2`), and a tag page. Tag pages exercise the
   custom `jekyll-tagging.rb` generator and are the most likely thing to break.
4. **Regression, after merge:** confirm the production deployment from `main`
   still succeeds, still shows Disqus, still omits `noindex`, and that
   `/Gemfile`, `/vendor/bundle/`, and `/docs/` remain 404 on the live site.

Step 4 is mandatory and not optional: the `exclude` rewrite is the one change in
this spec that touches the production build path.

## Risks

- **The `exclude` rewrite touches production.** Because Jekyll's `exclude`
  replaces rather than extends the defaults, an omission in the restated list
  would publish the Gemfile or the vendored gem tree to the live site. This is
  the highest-risk change in the spec despite being three lines of YAML, and is
  why verification step 4 is mandatory.
- **Wrangler action output names.** Cloudflare has renamed these across
  versions; pin the action and confirm the alias output empirically on the first
  run.
- **pages.dev preview visibility.** Previews are public and unauthenticated.
  Anyone with the URL can read a draft post. Cloudflare Access can gate them
  later if that matters.
