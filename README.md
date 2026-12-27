# Stephen Blog

The [blog](https://stephenkurniawan.com) is built with Astro. The Obsidian vault is the source for the homepage, posts, and their attachments. GitHub Actions syncs that content to this repository, and Cloudflare Workers builds and deploys the site from `main`.

## Publish from Obsidian

1. Draft posts in `_blog/drafts/` in the vault. Add `title`, `description`, and `pubDate` to the frontmatter. Use `updatedDate` for a revision date and `heroImage` for an optional cover.
2. Move ready posts into `_blog/PUBLISHED/`. Put shared public images in `_blog/attachment/`. Edit `_blog/PUBLISHED/home.md` to update the homepage.
3. Commit and sync the vault to GitHub. The **Publish Obsidian Blog** workflow runs daily at 07:17 Europe/Berlin. To publish sooner, run it from the vault repository's Actions tab or run the following from the vault root with an authenticated GitHub CLI.

   ```sh
   node scripts/publish-blog.mjs
   ```

   Add `--dry-run` to check that local published content matches GitHub without dispatching the workflow.

## How the sync works

The vault's `.github/workflows/publish-blog.yml` uses `BLOG_REPO_TOKEN` to access this repository. It selects the Macmini runner when the runner is online and idle, and otherwise uses GitHub-hosted Ubuntu. The runner check uses `RUNNER_STATUS_TOKEN`.

The workflow mirrors Markdown and supported images into `src/content/blog/`. Deleting a published file in the vault removes it from the site on the next sync. The workflow rejects symlinks and runs [the wikilink converter](scripts/convert-wikilinks.mjs) before comparing the result with the existing content. Links to notes outside the published folder appear as plain text on the site.

When the result changes, the workflow installs dependencies and builds the Astro site before pushing the generated content to `main`. Cloudflare builds the site and serves `dist/` as Worker assets, as configured in [wrangler.jsonc](wrangler.jsonc). If an update is missing, check the vault workflow run first, then check the Cloudflare deployment for the resulting commit.

## Develop the site locally

Use the Node.js version required by [package.json](package.json).

```sh
npm ci
npm run dev
```

Run `npm run build` to validate a production build and `npm run preview` to preview it. Edit published content in the vault so it survives the next sync. Edit the site title and description in [src/consts.ts](src/consts.ts), the public URL in [astro.config.mjs](astro.config.mjs), and the site logo in [public/site-logo.png](public/site-logo.png).

## Credits

The site uses styles adapted from [Bear Blog](https://github.com/HermanMartinus/bearblog/) and Themefisher's Bookworm Light. See the [Bookworm Light license](LICENSE-Bookworm-Light).
