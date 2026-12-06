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
- Node.js 22.18 or later if deploying with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/).
- Your app code pushed to a [GitHub](https://github.com/) or a [GitLab](https://about.gitlab.com/) repository (for Git-connected deployments).

## Cloudflare Workers

[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) serves the static files produced by `piral build` in `dist/release` directly from Cloudflare's global network, with support for SPA fallback routing and optional server-side code.

### Deploy with the Cloudflare CLI (`cf`)

1. Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) and authenticate with your Cloudflare account:

    ```sh
    npm install --global cf
    cf auth login
    ```

2. Build your Piral instance (this outputs the production app shell to `dist/release`):

    ```sh
    npm run build
    ```

3. Initialize Cloudflare Workers in your project root using automatic configuration:

    ```sh
    cf init .
    ```

    `cf init .` installs `cf`, adds `dev` and `deploy` scripts to *package.json*, and generates [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) and *wrangler.config.ts*. Add `.cloudflare/` to your *.gitignore* so local build output and generated types are not committed.

    ::: tip: Output directory for Piral
    Because a Piral app shell typically keeps its source HTML in `src/index.html` or `public/index.html` while `piral build` writes the release bundle to `dist/release`, update `assetsDirectory` in the generated *wrangler.config.ts* to `"dist/release"` so `cf dev` and `cf deploy` use your built release output. If your project does not have a source `index.html` for `cf init .` to detect, install `cf` locally (`npm install --save-dev cf`), create `cloudflare.config.ts` below, and pass `./dist/release` directly to `cf deploy`.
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

5. Preview your built app shell locally or deploy it to Cloudflare Workers:

    ```sh
    # Preview the built dist/release output locally (including SPA routes)
    cf dev

    # Deploy to Cloudflare Workers
    cf deploy
    ```

    You can also deploy the built `dist/release` directory directly without a `wrangler.config.ts` file:

    ```sh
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
    - **Deploy command:** `npx cf deploy ./dist/release` (or `npx cf deploy` if *wrangler.config.ts* sets `assetsDirectory` to `"dist/release"`)

5. Click **Save and Deploy**.

Cloudflare will build and deploy your production branch to your `workers.dev` subdomain (or custom domain) and generate preview URLs for non-production branches.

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
    - **Environment variables (advanced)**: By default, Cloudflare Pages uses Node.js 12.18.0, but the Piral CLI requires a higher version (at least 14).

    Add an environment variable with a **Variable name** of `NODE_VERSION` and a **Value** of `v14.19.2` or higher to tell Cloudflare to use a compatible Node version. Alternatively, add a `.nvmrc` file to your project to specify a Node version.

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
- When using `cf` and `cloudflare.config.ts`, ensure you are running Node.js 22.18 or later and have `"type": "module"` set in *package.json*.
