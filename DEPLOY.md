# Deployment Guide

## 1. Deploying the Web App
We recommend using **Vercel** for hosting as it provides excellent support for Single Page Applications (SPAs) and is free for hobby projects.

### Option A: Deploy via GitHub (Recommended)
1.  Push this project to a GitHub repository.
2.  Log in to [Vercel](https://vercel.com).
3.  Click **"Add New..."** -> **"Project"**.
4.  Import your GitHub repository.
5.  Framework Preset should automatically detect "Vite".
6.  Click **Deploy**.

### Option B: Deploy via Vercel CLI
1.  Install Vercel CLI: `npm i -g vercel`
2.  Run `vercel login`
3.  Run `vercel` in the project root.
4.  Follow the prompts (accept defaults).

## 2. Connecting to Telegram
Once you have your deployed URL (e.g., `https://my-gallery-app.vercel.app`), you need to tell Telegram about it.

1.  Open Telegram and search for **@BotFather**.
2.  Send `/newapp` (or `/editapp` if you already created a bot).
3.  Select your bot.
4.  Enter the name and description for your Mini App.
5.  When asked for the **Web App URL**, paste your Vercel URL (e.g., `https://my-gallery-app.vercel.app`).
6.  BotFather will give you a direct link to your Mini App (e.g., `t.me/mybot/appname`).

## 3. Configuration Notes
- The `vercel.json` file included in this project ensures that routing works correctly for a Single Page Application.
- If you use a different provider (Netlify, Cloudflare Pages), ensuring you have a rewrite rule pointing `/*` to `/index.html` is critical.
