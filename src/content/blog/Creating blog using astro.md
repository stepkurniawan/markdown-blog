---
title: Finally a blog !
description: How I publish Obsidian notes with Astro, GitHub Actions, and Cloudflare Workers.
pubDate: 2026-11-12
tags:
  - project
---

# Architecture

I want my blog to be free, modern, fast, and future proof. 
this is how i actually make it: 
1. **File types**: use markdown as my base because it's future-proof and very light and modern. currently everyone's using it for documentation. that makes sense right? it's easy to learn and very straightforward.
2. **Cloud**: i use cloudflare workers because they provide me with free plans up to certain points per month and i can ask the worker to update or show my website. 
3. **Domain**: the problem is that i still have to pay for my domain but for now i think it's not that expensive. i think i paid about €20 per month and that's just the thing that i have to pay. 
4. **Storage**: github because i have a private github. i will put my markdown files there and my pictures there so it should be good. 
5. **Editor**: Obsidian because i fell in love with it. it's offline-first. it's very light. i can do wiki links and i can export these wiki links into something else. 
6. **Renderer**: Astro because it's very fast, modern, and also light. it is basically also taking my markdown file as it is and then it only generates html files. it only loads the javascript when the user actually sees it so it's very lightweight. it's very blazing fast. 

## Git architecture
I will need to create a new repository, because i need 1 public repo. 
```
~/Obsidian/
├── .git/                 # Existing private repo
├── Personal/
├── Learning/
├── Projects/
└── blog/
    ├── drafts/
    ├── published/
    │   ├── hello-world.md
    │   └── learning-ai.md
    └── images/

~/repos/my-website/
├── .git/                 # Separate website repo
├── src/content/blog/
├── public/images/
└── astro.config.mjs
```

The private one will then publish to the public repo after a script is triggered. 

# Steps

# create new structure in my obsidian
because im already using my obsidian for my private life, i will create a new structure for the things that I want to publicize. 

```
Your-Obsidian-Vault/
├── .git/                    # Your existing repo
├── .obsidian/
├── Personal/
│
├── blog/
│   ├── Blog Dashboard.md
│   └── published/
│       ├── first-article.md
│       └── assets/
│           └── example.png
│
└── .github/
    └── workflows/
        └── publish-blog.yml   # We'll create this later
```
so something like this should be good. 


# Step 2: Prepare Astro template
This astro repo will be kept outside obsidian and will be synced with the public github repo. 
So nice that astro also have a blogging template
`npm create astro@latest -- --template blog`

# Step 3: Create a second repo
And then sync:
1. go to github
2. create new repo
3. go back to astro folder
4. `git remote add origin <github_repo>` 
5. `git push -u origin main`

# Step 4: Configure Astro for Cloudflare workers
use cloudflare wranglers

1. create `wrangler.jsonc` file in the root folder of the blog
2. 
```
{
  "name": "my-astro-blog",
  "compatibility_date": "2026-11-12",
  "assets": {
    "directory": "./dist"
  }
}
```
3. Install wrangler
```
npm install -D wrangler
npm run build
```

4. Commit and push

# Step 5: Connect Cloudflare to the website repository
Go to CloudFlare, go to **Worker and Pages** and create a new application.

![Pasted image 20261112130813](./attachment/Pasted%20image%2020261112130813.png)

And then just follow and use their default build comamnd and deploy command. 
`npm run build`
`npx wrangler deploy`

The website is now available in some sort of long url, like this
`markdown-blog.stepkurniawan.workers.dev`

# Step 6: Allow Github Actions to update your website repository

To do that, we need to create a PAT (Personal Access Token) to specifically push to the public repository from our private repo. 

under fine-grained token, give Content>Read and Write permission to the public blog repo. 
and save that PAT in the private repo's Settings > Secrets > Actions
to give the github action the permission to update files in the public repo. 


# Step 7: set up github actions 

in the private repo, set up github actions, by creating the file `.github/workflows/publish-blog.yml`
Something like this: 
```
name: Publish Obsidian Blog

  

on:

  schedule:

    - cron: "0 9 * * *"

      timezone: "Europe/Berlin"

  

  workflow_dispatch:

  

permissions:

  contents: read

  

concurrency:

  group: publish-obsidian-blog

  cancel-in-progress: false

  

jobs:

  publish:

    runs-on: ubuntu-latest

  

    steps:

      # Only check out the published folder

      - name: Checkout published Obsidian content

        uses: actions/checkout@v4

        with:

          path: vault

          sparse-checkout: __BLOG/PUBLISHED

  

      # Checkout the separate Astro repository

      - name: Checkout Astro website

        uses: actions/checkout@v4

        with:

          repository: stepkurniawan/markdown-blog

          ref: main

          path: website

          token: ${{ secrets.MARKDOWN_BLOG_REPO }}

  

      - name: Setup Node.js

        uses: actions/setup-node@v4

        with:

          node-version: "22"

  

      # Synchronize only approved Markdown and images

      - name: Synchronize and publish if changed

        shell: bash

        run: |

          set -euo pipefail

  

          test -d vault/_BLOG/PUBLISHED || {

            echo "Published folder not found"

            exit 1

          }

  

          # Do not allow symbolic links in public content

          if find vault/_BLOG/PUBLISHED -type l | grep -q .; then

            echo "Symlinks are not allowed in published content"

            exit 1

          fi

  

          mkdir -p website/src/content/blog

  
  

          # Sync published Obsidian articles

          rsync -a --delete --delete-excluded \

            --prune-empty-dirs \

            --include='*/' \

            --include='*.md' \

            --include='*.png' \

            --include='*.jpg' \

            --include='*.jpeg' \

            --include='*.webp' \

            --include='*.gif' \

            --include='*.svg' \

            --exclude='*' \

            vault/_BLOG/PUBLISHED/ website/src/content/blog/

  

          # Convert Obsidian Wikilinks

          node website/scripts/convert-wikilinks.mjs

  

          # Enter Astro repository

          cd website

  

          # Stage published content

          git add -A src/content/blog

  

          # Skip publishing if nothing changed

          if git diff --cached --quiet; then

            echo "No published changes. Skipping deployment."

            exit 0

          fi

  

          # Install dependencies and validate Astro build

          npm ci

          npm run build

  

          # Configure Git commit identity

          git config user.name "github-actions[bot]"

          git config user.email \

            "41898282+github-actions[bot]@users.noreply.github.com"

  

          # Commit and push changes

          git commit -m "Publish Obsidian blog updates"

          git push origin main
```


# Step 8: tests the whole thing

# Step 9: Connect your personal domain

1. Cloudflare > Workers & Pages 
2. Select `markdown-blog`
3. Settings > Domains & Routes > Add > Custom Domain
4. enter the hostname
