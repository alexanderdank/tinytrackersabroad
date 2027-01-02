# Deployment: development and production sites

This repository publishes two separate Hugo builds through Cloudflare Workers:

| Environment | Git branch | Hugo environment | Cloudflare Worker | URL |
| --- | --- | --- | --- | --- |
| Production | `main` | `production` (default) | `tinytrackersabroad` | https://tinytrackersabroad.com |
| Development | `dev` | `development` | `tinytrackersabroad-dev` | https://dev.tinytrackersabroad.com |

Every push to `dev` updates the development site. Every push to `main` updates
the production site. The development site is built with drafts included and is
marked `noindex, nofollow` (and disallowed in `robots.txt`), so it never competes
with the production site in search engines.

## Repository configuration

- `hugo.toml` — shared config plus production defaults (`baseURL` = production,
  `theme = "ananke"`, `enableRobotsTXT = true`).
- `config/development/hugo.toml` — overrides used only when the Hugo environment
  is `development` (currently the dev `baseURL`, which fixes canonical and
  Open Graph URLs on the dev site).
- `wrangler.jsonc` — Cloudflare Worker config for production.
- `wrangler.dev.jsonc` — Cloudflare Worker config for development
  (`name = "tinytrackersabroad-dev"`, custom domain `dev.tinytrackersabroad.com`).

Hugo selects the environment from `--environment` (or `HUGO_ENVIRONMENT`).
`hugo server` and `--environment development` use the development overrides;
a plain `hugo` build is production.

## One-time Cloudflare setup

The production Worker (`tinytrackersabroad`, branch `main`) already exists. Make
sure its settings are:

- **Production branch:** `main`
- **Build command:** `hugo --minify`
- **Deploy command:** `npx wrangler deploy` (uses `wrangler.jsonc`)
- **Build variable:** `HUGO_VERSION` = `0.174.0` (or the Hugo version you want to pin)
- **Preview / non-production branch builds:** off (optional; avoids duplicate builds for `dev` pushes)

Then create a second Worker for development:

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Import a repository**
   (connect the same GitHub repo `alexanderdank/tinytrackersabroad`).
2. Name the Worker **`tinytrackersabroad-dev`**.
3. Set the **production branch** for this Worker to **`dev`**.
4. **Build command:** `hugo --minify --environment development -D`
   (`-D` includes drafts; remove it if you do not want drafts on the dev site).
5. **Deploy command:** `npx wrangler deploy --config wrangler.dev.jsonc`.
6. Add the build variable `HUGO_VERSION` = `0.174.0` (same version as production).
7. Turn off preview / non-production branch builds for this Worker as well.
8. Push to `dev` once. The `routes` entry in `wrangler.dev.jsonc` attaches the
   custom domain `dev.tinytrackersabroad.com` automatically. `workers_dev` is
   disabled so the dev site is only reachable through that hostname (not the
   public `*.workers.dev` alias).

If your Cloudflare zone cannot create `dev.tinytrackersabroad.com`, remove the
`routes` block from `wrangler.dev.jsonc`, set `"workers_dev": true`, and update
`baseURL` in `config/development/hugo.toml` to the `workers.dev` URL to keep
canonical links accurate.

### Restrict the dev site with Cloudflare Access

The dev site is public unless protected. To limit it to your own email:

1. Cloudflare dashboard → **Zero Trust** → **Access** → **Applications** →
   **Add an application** → **Self-hosted**.
2. Application name: `Tiny Trackers Abroad Dev`.
3. Application domain: subdomain `dev`, domain `tinytrackersabroad.com`
   (path left empty).
4. Add a policy: action **Allow**, include **Emails** → your Cloudflare account
   email (e.g. `alexander.dank@outlook.com`).
5. Save. Log in with the one-time PIN sent to that email when visiting
   `https://dev.tinytrackersabroad.com`.

## Day-to-day workflow

```sh
# 1. Work on the development branch (or a feature branch created from dev)
git switch dev

# 2. Preview locally with drafts, hot reload on http://localhost:1313
hugo server -D

# 3. Commit and push -> Cloudflare builds https://dev.tinytrackersabroad.com
git add .
git commit -m "add post: ..."
git push origin dev

# 4. Check the change on the dev site. When you are happy, promote to production:
git switch main
git merge dev
git push origin main
```

Notes:

- Do not commit directly to `main` for normal content changes; let changes go
  through `dev` first so they are tested on the dev site.
- Drafts (`draft: true`) appear on the dev site because of `-D`, but never on
  production. Set `draft: false` before merging to `main`.
- Production build check before promoting (same as Cloudflare production):

  ```sh
  hugo --minify
  ```

- To verify the development build locally:

  ```sh
  hugo --minify --environment development -D
  ```

  The output in `./public` will use the dev `baseURL` and contain
  `<meta name="robots" content="noindex, nofollow">`.

- `public/` is generated output and is ignored by git; never edit or commit it.
