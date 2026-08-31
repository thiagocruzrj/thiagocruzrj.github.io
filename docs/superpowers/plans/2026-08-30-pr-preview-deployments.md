# PR Preview Deployments Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every pull request gets a navigable preview of the blog at a stable URL, posted as a comment on the PR.

**Architecture:** A new GitHub Actions workflow builds the PR's head commit with the same pinned Ruby 3.2 toolchain production uses, then uploads `_site` to Cloudflare Pages in Direct Upload mode. Cloudflare hosts only — it never builds and has no repository access. Production deployment via `.github/workflows/jekyll.yml` is untouched.

**Tech Stack:** Jekyll 4.4.1, Ruby 3.2 (CI) / 4.0.6 (local), GitHub Actions, Cloudflare Pages (Direct Upload), wrangler-action v3.

**Spec:** `docs/superpowers/specs/2026-08-30-pr-preview-deployments-design.md`

## Global Constraints

- Cloudflare Pages project name is exactly `livingcloud-blog`. Preview URLs are `https://pr-<N>.livingcloud-blog.pages.dev`.
- CI builds on Ruby `3.2` — matching `.github/workflows/jekyll.yml` exactly. Never bump it in this work.
- Workflow trigger is `pull_request`. **Never `pull_request_target`** — that would expose the Cloudflare token to fork PRs.
- Workflow permissions are exactly `contents: read` and `pull-requests: write`.
- Secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` already exist in the repo. Do not recreate them.
- **Jekyll's `exclude:` key UNIONS with its built-in defaults rather than replacing them** (see `add_default_excludes` in `lib/jekyll/configuration.rb`). Restating the defaults in the `exclude:` block is documentation, not a requirement — Jekyll excludes `Gemfile` and the vendored gem tree either way.
- Do not modify `.github/workflows/jekyll.yml`.
- Local Bundler is 4.0.16 but `Gemfile.lock` says `BUNDLED WITH 2.7.2`. A local `bundle install` can rewrite the lockfile. **`Gemfile.lock` must never be committed as part of this work.**

## File Structure

| File | Change | Responsibility |
| --- | --- | --- |
| `.github/workflows/pr-preview.yml` | Create | Build PR head, deploy to Cloudflare, comment the URL |
| `_config.yml` | Modify | Restated `exclude:` list keeping `docs/` out of the published site |
| `_includes/head.html` | Modify | `noindex` meta on non-production builds |
| `_layouts/post.html` | Modify | Gate Disqus to production only |

---

### Task 1: Establish the local build baseline

Determines whether Tasks 2 and 3 can be verified locally or must defer to CI. No commit — this task only produces knowledge and a clean tree.

**Files:**
- Modify: none (any `Gemfile.lock` change must be reverted)

**Interfaces:**
- Produces: a known-working `BUILD_CMD` used verbatim by Tasks 2 and 3, or the finding that local builds are unavailable.

- [ ] **Step 1: Put Ruby on PATH and confirm the toolchain**

```bash
cd "C:/Users/thiago-px/Documents/thiagocruzrj/thiagocruzrj.github.io"
export PATH="/c/Ruby40-x64/bin:$PATH"
ruby -v && bundle -v
```

Expected: `ruby 4.0.6` and `Bundler version 4.0.16`. Git Bash omits this directory by default, so the `export` is required in every task that builds.

- [ ] **Step 2: Install gems**

```bash
bundle config set --local path 'vendor/bundle'
bundle install --jobs 4 --retry 3
```

Expected: success. The lockfile already lists the `x64-mingw-ucrt` platform with precompiled `nokogiri 1.18.10`, so no native compilation should be needed.

- [ ] **Step 3: Revert any lockfile rewrite**

```bash
git status --short Gemfile.lock
git checkout -- Gemfile.lock 2>/dev/null || true
git status --short Gemfile.lock
```

Expected: the final `git status` prints nothing. Bundler 4 upgrading `BUNDLED WITH` to 4.0.16 would break CI, which runs Bundler 2.x.

- [ ] **Step 4: Attempt a production build**

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

Expected: `done in N seconds`. Jekyll 4.4.1 on Ruby 4.0 is untested; the `_plugins/` shims exist to absorb exactly this.

- [ ] **Step 5: Record the outcome**

If Step 4 succeeded, `BUILD_CMD` for later tasks is:

```bash
export PATH="/c/Ruby40-x64/bin:$PATH" && bundle exec jekyll build
```

If Step 4 failed, **stop and report the error**. Tasks 2 and 3 then commit their changes unverified, and Task 5 becomes the sole verification gate. Do not attempt to fix Ruby 4.0 incompatibilities — that is out of scope for this plan.

- [ ] **Step 6: No commit**

This task changes no tracked files. Confirm with `git status --short` — expected output is empty (`_site/` and `vendor/` are already gitignored; verify with `cat .gitignore` if anything appears).

---

### Task 2: Keep `docs/` out of the published site

Highest-risk task in the plan: it is the only change that alters the production build.

**Files:**
- Modify: `_config.yml` (between the `include:` and `sass:` blocks)

**Interfaces:**
- Consumes: `BUILD_CMD` from Task 1.
- Produces: nothing later tasks depend on.

- [ ] **Step 1: Demonstrate the failure**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
bundle exec jekyll build
ls _site/docs/superpowers/specs/
```

Expected: the spec markdown file is listed. This is the bug — committed design docs would be served at `https://thiagocruzrj.github.io/docs/...`.

- [ ] **Step 2: Confirm the defaults currently protect the other paths**

```bash
ls _site/Gemfile _site/vendor 2>&1
```

Expected: `No such file or directory` for both. This is the behaviour Step 3 must preserve.

- [ ] **Step 3: Add the exclude block**

In `_config.yml`, insert between the `include:` block and the `sass:` block:

```yaml
# Excluded from the build.
# NOTE: this list REPLACES Jekyll's built-in defaults, it does not extend them.
# The first ten entries ARE the defaults and must stay.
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

- [ ] **Step 4: Verify the fix and the absence of regression**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
bundle exec jekyll build
echo "--- all four must say 'gone' ---"
for p in _site/docs _site/Gemfile _site/Gemfile.lock _site/vendor; do
  [ -e "$p" ] && echo "STILL PRESENT: $p" || echo "gone: $p"
done
echo "--- site itself must still build ---"
ls _site/index.html && ls _site/2026-05-18-ingress-nginx-is-retired/index.html
```

Expected: four `gone:` lines, then both `ls` calls succeed. A `STILL PRESENT` line for anything other than `_site/docs` means the defaults were dropped — re-check the list against Step 3.

- [ ] **Step 5: Commit**

```bash
git add _config.yml
git commit -m "fix: exclude docs/ from the Jekyll build

Jekyll's exclude key replaces its built-in defaults rather than
extending them, so the default list is restated verbatim alongside
docs/. Without the restatement the build would begin publishing
Gemfile and the vendored gem tree."
```

---

### Task 3: Gate Disqus and add `noindex` on non-production builds

**Files:**
- Modify: `_layouts/post.html:95`
- Modify: `_includes/head.html` (insert after line 7)

**Interfaces:**
- Consumes: `BUILD_CMD` from Task 1.
- Produces: the `JEKYLL_ENV=preview` behaviour that Task 4's workflow relies on.

- [ ] **Step 1: Demonstrate both failures**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
JEKYLL_ENV=preview bundle exec jekyll build
POST=_site/2026-05-18-ingress-nginx-is-retired/index.html
grep -c 'disqus_thread' "$POST"   # expect: 1 or more  (BUG - comments on a preview)
grep -c 'noindex' "$POST"          # expect: 0          (BUG - preview is indexable)
```

Expected: a non-zero count then `0`. Both are the defects being fixed.

- [ ] **Step 2: Gate the Disqus include**

In `_layouts/post.html`, line 95 currently reads:

```liquid
 {% if site.disqus-identifier and site.disqus-identifier != '' %} {% include disqus-comments.html %} {% endif %}
```

Replace it with:

```liquid
 {% if jekyll.environment == "production" and site.disqus-identifier and site.disqus-identifier != '' %} {% include disqus-comments.html %} {% endif %}
```

- [ ] **Step 3: Add the robots meta**

In `_includes/head.html`, immediately after line 7 (the `<meta name="description">` line) and before the `<!-- Open Graph tags for social sharing -->` comment, insert:

```liquid

  {% if jekyll.environment != "production" %}<meta name="robots" content="noindex, nofollow">{% endif %}
```

- [ ] **Step 4: Verify preview behaviour**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
JEKYLL_ENV=preview bundle exec jekyll build
POST=_site/2026-05-18-ingress-nginx-is-retired/index.html
grep -c 'disqus_thread' "$POST"   # expect: 0
grep -c 'noindex' "$POST"          # expect: 1
```

Expected: `0` then `1`.

- [ ] **Step 5: Verify production behaviour is unchanged**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
JEKYLL_ENV=production bundle exec jekyll build
POST=_site/2026-05-18-ingress-nginx-is-retired/index.html
grep -c 'disqus_thread' "$POST"   # expect: 1 or more
grep -c 'noindex' "$POST"          # expect: 0
```

Expected: non-zero then `0`. This is the regression gate — production must behave exactly as it did before Task 3.

- [ ] **Step 6: Commit**

```bash
git add _layouts/post.html _includes/head.html
git commit -m "feat: suppress Disqus and add noindex outside production

Preview builds are publicly reachable, so they must not be indexed and
must not register Disqus threads against pages.dev URLs in the
production shortname."
```

---

### Task 4: Add the preview workflow

**Files:**
- Create: `.github/workflows/pr-preview.yml`

**Interfaces:**
- Consumes: `JEKYLL_ENV=preview` behaviour from Task 3; the `livingcloud-blog` Cloudflare project; both repo secrets.
- Produces: a PR comment containing `https://pr-<N>.livingcloud-blog.pages.dev`.

- [ ] **Step 1: Create the workflow file**

Create `.github/workflows/pr-preview.yml` with exactly this content:

```yaml
name: PR Preview

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: preview-${{ github.event.number }}
  cancel-in-progress: true

jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.2'
          bundler-cache: true

      - name: Install dependencies
        run: |
          bundle config set --local path 'vendor/bundle'
          bundle install --jobs 4 --retry 3

      - name: Build with Jekyll
        run: bundle exec jekyll build
        env:
          JEKYLL_ENV: preview

      - name: Deploy to Cloudflare Pages
        id: deploy
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: pages deploy _site --project-name=livingcloud-blog --branch=pr-${{ github.event.number }}

      - name: Comment the preview URL
        uses: actions/github-script@v7
        env:
          ALIAS_URL: ${{ steps.deploy.outputs.pages-deployment-alias-url }}
          PR_NUMBER: ${{ github.event.number }}
        with:
          script: |
            const marker = '<!-- pr-preview -->';
            const url = process.env.ALIAS_URL
              || `https://pr-${process.env.PR_NUMBER}.livingcloud-blog.pages.dev`;
            const body = [
              marker,
              '### Preview deployed',
              '',
              `**${url}**`,
              '',
              `Built from \`${context.sha.substring(0, 7)}\`. This URL is stable for the life of the PR and updates on every push.`,
            ].join('\n');

            const { data: comments } = await github.rest.issues.listComments({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
            });
            const existing = comments.find(c => c.body && c.body.includes(marker));

            if (existing) {
              await github.rest.issues.updateComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                comment_id: existing.id,
                body,
              });
            } else {
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: context.issue.number,
                body,
              });
            }
```

Note the `ALIAS_URL` fallback: the spec requires the *alias* URL, never the per-deployment URL, because only the alias stays valid across pushes. If `pages-deployment-alias-url` is empty on the first real run, the constructed fallback is already correct — no code change needed.

- [ ] **Step 2: Validate the YAML parses**

```bash
export PATH="/c/Ruby40-x64/bin:$PATH"
ruby -ryaml -e "YAML.load_file('.github/workflows/pr-preview.yml'); puts 'YAML OK'"
```

Expected: `YAML OK`. A syntax error here would otherwise only surface after pushing.

- [ ] **Step 3: Confirm the production workflow is untouched**

```bash
git status --short .github/workflows/
```

Expected: only `?? .github/workflows/pr-preview.yml`. If `jekyll.yml` appears as modified, revert it — the plan forbids changing it.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/pr-preview.yml
git commit -m "feat: add PR preview deployments via Cloudflare Pages

Builds each PR with the same pinned Ruby 3.2 toolchain as production,
uploads _site to Cloudflare Pages in Direct Upload mode, and posts the
stable per-PR alias URL as a sticky comment.

Uses pull_request rather than pull_request_target so the Cloudflare
token is never exposed to fork PRs."
```

---

### Task 5: Open the PR and verify end-to-end

The workflow runs from the PR head, so this PR tests the very workflow it adds.

**Files:**
- Modify: none

**Interfaces:**
- Consumes: everything from Tasks 2–4.

- [ ] **Step 1: Push the branch and open the PR**

```bash
cd "C:/Users/thiago-px/Documents/thiagocruzrj/thiagocruzrj.github.io"
git push -u origin feat/pr-preview-deployments
gh pr create --title "feat: PR preview deployments via Cloudflare Pages" \
  --body "Implements docs/superpowers/specs/2026-08-30-pr-preview-deployments-design.md

Adds a preview workflow, gates Disqus and adds noindex outside production, and excludes docs/ from the build. This PR is its own first test case."
```

`GH_CONFIG_DIR` is set automatically for this folder, so `gh` authenticates as `thiagocruzrj`.

- [ ] **Step 2: Watch the run**

```bash
RUN=$(gh run list --workflow=pr-preview.yml --branch feat/pr-preview-deployments \
        --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
```

The run ID must be passed explicitly — a bare `gh run watch` opens an interactive picker and will hang in a non-interactive shell.

Expected: the `preview` job succeeds. If the deploy step fails on credentials, the API token scope is wrong — it needs **Account → Cloudflare Pages → Edit**.

- [ ] **Step 3: Capture the preview URL**

```bash
PR=$(gh pr view --json number --jq .number)
URL="https://pr-${PR}.livingcloud-blog.pages.dev"
echo "$URL"
gh pr view --json comments --jq '.comments[].body' | grep -o 'https://pr-[^ )]*'
```

Expected: the comment exists and its URL matches `$URL`.

- [ ] **Step 4: Verify every route renders**

```bash
for path in "" "2026-05-18-ingress-nginx-is-retired/" "page/2/" "tag/kubernetes/"; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "$URL/$path")
  echo "$code  /$path"
done
```

Expected: `200` for all four. The tag route exercises the custom `_plugins/jekyll-tagging.rb` generator and is the most likely to break.

- [ ] **Step 5: Verify the preview is non-indexable and leaks nothing**

```bash
curl -s "$URL/2026-05-18-ingress-nginx-is-retired/" | grep -c 'noindex'      # expect: 1
curl -s "$URL/2026-05-18-ingress-nginx-is-retired/" | grep -c 'disqus_thread' # expect: 0
for p in docs/superpowers/specs/ Gemfile vendor/bundle/; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' "$URL/$p")  /$p"   # expect: 404
done
```

Expected: `1`, `0`, then three `404`s.

- [ ] **Step 6: Verify the comment is sticky, not duplicated**

```bash
git commit --allow-empty -m "chore: trigger preview rebuild"
git push
sleep 10   # let the new run register before querying for it
RUN=$(gh run list --workflow=pr-preview.yml --branch feat/pr-preview-deployments \
        --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
gh pr view --json comments --jq '[.comments[].body | select(contains("pr-preview"))] | length'
```

Expected: `1`. A `2` means the find-and-update logic is broken.

---

### Task 6: Merge and confirm production is unharmed

Mandatory. Task 2 modified the production build path.

**Files:**
- Modify: none

- [ ] **Step 1: Merge**

```bash
gh pr merge --squash --delete-branch
```

- [ ] **Step 2: Wait for the production deploy**

```bash
sleep 10   # let the merge-triggered run register
RUN=$(gh run list --workflow=jekyll.yml --branch main \
        --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
```

Expected: the `Deploy Jekyll site to Pages` workflow succeeds on `main`. GitHub Pages can serve stale content for up to a minute after the run completes, so if Step 3 shows unexpected results, re-run it once before concluding anything is broken.

- [ ] **Step 3: Verify production still behaves correctly**

```bash
P=https://thiagocruzrj.github.io
curl -s "$P/2026-05-18-ingress-nginx-is-retired/" | grep -c 'disqus_thread'  # expect: 1 or more
curl -s "$P/2026-05-18-ingress-nginx-is-retired/" | grep -c 'noindex'         # expect: 0
for p in docs/superpowers/specs/ Gemfile Gemfile.lock vendor/bundle/ .sass-cache/; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' "$P/$p")  /$p"   # expect: 404
done
```

Expected: non-zero, `0`, then five `404`s. **A `200` on `/Gemfile` or `/vendor/bundle/` means the restated exclude list dropped a default — revert Task 2's commit immediately and re-check the list.**

- [ ] **Step 4: Confirm the site still serves**

```bash
for path in "" "page/2/" "tag/kubernetes/"; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' "https://thiagocruzrj.github.io/$path")  /$path"
done
```

Expected: `200` for all three.

---

## Known Consequences

- **Fork PRs fail rather than skip.** Per the spec, no `if` guard is placed on the job. A PR from a fork will show a red check on the deploy step because secrets are unavailable. This is deliberate — it is visible rather than silent. If it becomes noisy, add `if: github.event.pull_request.head.repo.full_name == github.repository` to the `preview` job.
- **Previews are public and unauthenticated.** Anyone with the URL can read an unpublished draft. Cloudflare Access can gate `pages.dev` later if that matters.
- **No cleanup on PR close.** Cloudflare retains deployments; the free tier absorbs this comfortably.
