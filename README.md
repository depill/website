# supergut.is

Corporate and product site for Supergut ehf, kennitala 430524-2160. Built with Astro and deployed as static assets on Cloudflare Workers. No runtime database or server application is required.

## Run locally

Use Node.js 22.12+ (Node 24 recommended).

```sh
npm ci
npm run dev
```

Open the local URL printed by Astro, normally http://localhost:4321.

## Content

The Icelandic homepage links to product details and guides. Add guides under `src/content/docs/` with `npm run new -- doc pos/example "Example"`. Set lang to is and remove the draft flag when ready. Personal writing, RSS and process notes are excluded from the corporate build. The separate depill.is Worker is outside this deployment.

## Deploy

Your Cloudflare account must manage the `supergut.is` zone for the configured custom domain.

```sh
npx wrangler login
npm run deploy
```

`npm run deploy` checks the project, builds it, and uploads `dist/`. The custom domains in `wrangler.jsonc` connect the Worker to both `supergut.is` and `www.supergut.is`. Both serve the same site, with canonical URLs pointing to `https://supergut.is`. If Cloudflare reports an existing conflicting DNS record, review the existing record in your account before changing it.

To deploy to a `workers.dev` address first, remove the `routes` array from `wrangler.jsonc` and add `"workers_dev": true`. Restore the route when you are ready to connect `supergut.is`.

### Deploy automatically with GitHub Actions

The included workflow in `.github/workflows/deploy.yml` checks pull requests and deploys every successful push to `main`, including Markdown changes. You can also run **Actions → Check and deploy → Run workflow** on `main` to publish manually.

1. Create a GitHub repository with **the contents of this `website` folder at the repository root**. Include `.github/`, `package.json`, `package-lock.json`, and `wrangler.jsonc`. The workflow assumes this layout.
2. In Cloudflare, create an API token using the **Edit Cloudflare Workers** template. Scope it to the account that owns the Worker and the `supergut.is` zone, retaining the template’s Workers and route permissions for custom-domain deployment. Copy your **Account ID** from the Cloudflare dashboard (not the Zone ID).
3. In your GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

   | Secret                  | Value                                          |
   | ----------------------- | ---------------------------------------------- |
   | `CLOUDFLARE_API_TOKEN`  | The Cloudflare API token                       |
   | `CLOUDFLARE_ACCOUNT_ID` | The account ID that owns the Worker and domain |

4. Push to `main`, or rerun the workflow if your first push happened before you added the secrets. The workflow installs locked dependencies, checks the content and types, builds the site, validates the Wrangler configuration, and deploys the built files to the `supergut-is` Worker and `supergut.is` custom domain.

Cloudflare’s [GitHub Actions guide](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) explains the API token and account setup. No Cloudflare Workers Builds connection is needed when using this workflow; avoid enabling a second deployment pipeline for the same repository.

The workflow only gives Cloudflare secrets to the deployment step on `main`. Pull requests, including public fork PRs, run checks without deployment credentials. The GitHub token has read-only repository access, action versions are pinned to commit SHAs, and production runs finish before another deployment starts.

For a public repository, **draft Markdown is still visible in the repository**, even though it is excluded from the website. Keep credentials in GitHub secrets and unpublished confidential material outside the repository.

If you instead keep the site in a `website/` subfolder of a larger repository, move `.github/workflows/deploy.yml` to that repository’s root `.github/workflows/`, set `jobs.website.defaults.run.working-directory: website`, and add `cache-dependency-path: website/package-lock.json` to the Node setup step.

## Verify before publishing

```sh
npm run deploy:check
```

This runs the type/content check, generates the static site, and performs a Wrangler deployment dry run without uploading it. To exercise Cloudflare’s local asset routing and 404 page:

```sh
npm run preview:worker
```

This project has not been deployed by its initial setup. Real domain routing and GitHub comments require your account configuration and a live check after deployment.

## Change the site

The colour palette, icon sources and usage guidance are saved in [docs/brand.md](docs/brand.md).

- Identity and comment settings: `src/site.ts`
- Home page: `src/pages/index.astro`
- About page: `src/pages/about.astro`
- Header, footer, and page metadata: `src/layouts/Base.astro`
- Colours, typography, and responsive layouts: `src/styles/global.css`
- Canonical domain: `astro.config.mjs` and `src/site.ts`
- Hosting domain: `wrangler.jsonc`
- Sitemap domain: `public/robots.txt`

The site serves DM Sans locally. The sitemap is at `/sitemap-index.xml`.
