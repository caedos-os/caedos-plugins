# Caedos Cloud

**Ask Claude once, and the job keeps running after the chat ends.**

Use it for work that repeats: monitor a web page, get price alerts, watch for outages, follow a feed, or compare your numbers each week. Claude writes a small program for the job and installs it in your own Caedos Cloud workspace. It runs there even when your computer is off, and keeps a record of every run. Nothing goes to your channels or APIs until you allow it.

## What you can ask for

- "Check my competitor's pricing page every 10 minutes and tell me only when a price changes."
- "Keep a page that lists the newest Hacker News stories that mention my product, updated every 15 minutes."
- "When React puts out a new version, read the release notes and tell me only if it has breaking changes."

## What it can't do

- Run at a set time of day. A job runs every so many minutes or hours, and at most every 5 minutes.
- Read a page that needs JavaScript to show its content. If the site has a feed or an API, it can read that instead.
- Search the web or follow links on its own. It reads the addresses you give it.

Claude tells you if your job doesn't fit.

## What it costs

The plugin is free. It needs a Caedos Cloud plan:

- $12 a month plus any tax due, or £11 in the UK and €13 in the EU with VAT included.
- Paid monthly, in advance. Ask within 14 days of your first payment and you get it back.
- It covers up to 25 jobs and $1 of AI model use a month. Most jobs use no model.

Places are limited while it's new. [Prices](https://caedos.com/pricing#cloud) · [Refunds](https://caedos.com/legal/refunds)

There's also a free version of Caedos for your own computer. The computer has to stay awake, and you need an AI that can reach it, such as Claude Code. [Run it yourself](https://caedos.com/start)

## Set it up

1. Add this plugin.
2. Click **Finish setup**, then connect **caedos-cloud**. If Claude asks you to add it first, click **Add…**, **Continue** and **Add**.
3. Sign in with your email. If you're new, you choose the plan here. Then click **Allow**.
4. Start a new chat and say what you want.

Claude calls each job a synth: the small program it writes to do it. You can see, pause or stop your jobs at [app.caedos.cloud](https://app.caedos.cloud).

## What it sends

- The plugin is instructions for Claude and one address. It runs nothing on your computer and stores nothing.
- Once you connect it, Claude sends the jobs you ask for to your workspace, through mcp.caedos.cloud, and reads back what they did.
- Your workspace keeps your jobs, what they read and a record of each run.
- In some jobs, another AI model writes the result. When a job needs something judged or summarised, Caedos sends the job's instructions and what it read to an AI model outside your chat, and that model writes the answer you get. It's a Claude model run by Anthropic or, if you add your own key, a model run by Anthropic, OpenAI or xAI. Caedos can also use that model to repair a job.

[Privacy](https://caedos.com/legal/cloud-privacy) · [Terms](https://caedos.com/legal/cloud-terms)

## Help

Write to support@caedos.com. To report a security problem, see [caedos.com/security](https://caedos.com/security).

Caedos isn't made or endorsed by Anthropic.
