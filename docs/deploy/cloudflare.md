---
title: Cloudflare
description: How to deploy your Piral instance to the web using Cloudflare Workers or Cloudflare Pages.
---

# ![Cloudflare Logo](../logos/cloudflare.svg){height=24px} Deploy your Piral instance to Cloudflare

You can deploy your Piral instance on [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) to serve your app shell globally with built-in SPA routing and optional edge compute, or on [Cloudflare Pages](https://pages.cloudflare.com/).

This guide includes:

- [Cloudflare Workers](#cloudflare-workers)
  - [Deploy with the Cloudflare CLI (`cf`)](#deploy-with-the-cloudflare-cli-cf)
  - [Deploy with Git (Workers Builds)](#deploy-with-git-workers-builds)
- [Cloudflare Pages](#cloudflare-pages)
  - [How to deploy a site with Git](#how-to-deploy-a-site-with-git)
  - [How to deploy a site using Wrangler](#how-to-deploy-a-site-using-wrangler)

## Prerequisites

To get started, you will need:

- A Cloudflare account. If you don't already have one, you can create a free Cloudflare account during the process.
- The latest patch of a supported Node.js LTS release if deploying with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/).
- Your app code pushed to a [GitHub](https://github.com/) or a [GitLab](https://about.gitlab.com/) repository (for Git-connected deployments).

## Cloudflare Workers

[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) serves the static files produced by `piral build` in `dist/release` directly from Cloudflare's global network, with support for SPA fallback routing and optional server-side code.

### Deploy with the Cloudflare CLI (`cf`)

1. Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) and authenticate with your Cloudflare account:

    ```sh
    npm install --global cf@latest
    cf auth login
    ```

2. Build your Piral instance (this outputs the production app shell to `dist/release`):

    ```sh
    npm run build
    ```

3. Install `cf` locally so [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) can import `cf/config`. Add `.cloudflare/` to your *.gitignore*.

    ```sh
    npm install --save-dev cf@latest
    ```

    ::: tip: Output directory for Piral
    Pass `./dist/release` directly to `cf deploy`. Automatic detection with `cf init .` can select a source directory such as `src` or `public` rather than Piral's nested release bundle.
    :::

4. Enable SPA fallback routing in `cloudflare.config.ts` so client-side routes and page refreshes serve `index.html`:

    ```ts
    import { defineConfig } from "cf/config";

    export default defineConfig({
      worker: {
        name: "my-piral-instance",
        compatibilityDate: "2026-11-27",
        assets: {
          notFoundHandling: "single-page-application",
        },
      },
    });
    ```

    Set `"type": "module"` in *package.json* so Node.js loads `cloudflare.config.ts` as an ES module.

5. Check the built app shell without uploading files, then deploy it to Cloudflare Workers:

    ```sh
    cf deploy ./dist/release --dry-run
    cf deploy ./dist/release
    ```

    When `cloudflare.config.ts` is present, `cf deploy ./dist/release` automatically applies its Worker settings (including `name` and `assets.notFoundHandling`). For automated CI pipelines such as GitHub Actions, set `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` and run `npm run build` followed by `npx cf deploy ./dist/release` (see [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)).

### Deploy with Git (Workers Builds)

Use [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) to build and deploy your Piral instance automatically on every push:

1. Push your code (including `cloudflare.config.ts`) to your GitHub or GitLab repository.
2. Log in to the Cloudflare dashboard and navigate to **Workers & Pages** > **Create application**.
3. Select **GitHub** or **GitLab**, authenticate if prompted, and choose your repository.
4. Configure your project build settings:

    - **Build command:** `npm run build`
    - **Deploy command:** `npx cf deploy ./dist/release`
    - **Preview command:** `npx cf previews deploy ./dist/release`

5. Click **Save and Deploy**.

Cloudflare will build and deploy your production branch to your `workers.dev` subdomain (or custom domain) and generate preview URLs for non-production branches when preview builds are enabled.

## Cloudflare Pages

You can also deploy your Piral instance on [Cloudflare Pages](https://pages.cloudflare.com/), a platform for frontend developers to collaborate and deploy static (JAMstack) and SSR websites.

### How to deploy a site with Git

1. Set up a new project on Cloudflare Pages.
2. Push your code to your git repository (GitHub, GitLab).
3. Log in to the Cloudflare dashboard and select your account in **Account Home** > **Pages**.
4. Select **Create a new Project** and the **Connect Git** option.
5. Select the git project you want to deploy and click **Begin setup**
6. Use the following build settings:

    - **Framework preset**: `None`
    - **Build command:** `npm run build`
    - **Build output directory:** `dist/release`
    - **Environment variables (advanced)**: To use the same Node.js version as your local build, set `NODE_VERSION` or add a `.nvmrc` file to your project.

7. Click the **Save and Deploy** button.

### How to deploy a site using Wrangler

1. Install [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/get-started/).
2. Authenticate Wrangler with your Cloudflare account using `wrangler login`.
3. Run your build command.
4. Deploy using `npx wrangler pages deploy dist/release`.

    ```sh
    # Install Wrangler CLI
    npm install -g wrangler
    # Login to Cloudflare account from CLI
    wrangler login
    # Run your build command
    npm run build
    # Create new deployment
    npx wrangler pages deploy dist/release
    ```

After your assets are uploaded, Wrangler will give you a preview URL to inspect your site. When you log into the Cloudflare Pages dashboard, you will see your new project.

#### Enabling Preview locally with Wrangler

For the preview to work, you must install `wrangler`:

```sh
npm install wrangler --save-dev
```

It's then possible to update or add a preview script to run `wrangler` in the *package.json*:

```json
{
  // ...
  "scripts": {
    // ...
    "preview": "wrangler pages dev ./dist/release"
  }
}
```

## Troubleshooting

- If you're encountering build errors, double-check that the version of `node` you're using locally (`node -v`) matches the version configured in your environment (`NODE_VERSION` or `.nvmrc`).
- When using `cf` and `cloudflare.config.ts`, ensure you are running the latest patch of a supported Node.js LTS release and have `"type": "module"` set in *package.json*.
