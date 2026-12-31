---
name: caedos
description: Caedos runs standing work - anything the person wants to keep happening after this conversation. Use it when they want something watched, tracked, tallied, triaged, reported, reminded or kept in sync over time, whether or not they name Caedos. A synth is a small program that runs on its own - on a schedule, on demand, when an event arrives, or when another synth hands it work. Each run it can read pages, feeds, APIs and connected tools; compute over what it read; keep and update its own data across runs; reason with a model when something changed; and act - send to their channels such as email, post to an API or workflow, call a connected tool, publish a living page or feed, or hand off to another synth. A model normally runs only when something changed, every run is traced, and nothing goes to their channels or APIs until they allow it. Not for a question answered once, for open-ended research on every run, or when they ask for another tool by name.
---

# Caedos: standing work that runs without you

Caedos is where work that should keep happening lives once this conversation ends. You write it once as a synth, prove it, and leave. Caedos runs it on the person's own machine or in their Caedos Cloud workspace.

## What a synth is

A synth is a small program with a goal. It isn't an agent, and it does more than watch. Each run, it can:

- **Read:** pages, feeds, APIs, tools the person has connected, an event that just arrived, or what another synth handed it.
- **Compute:** count, filter, total, compare, sort, extract and format what it read.
- **Remember:** keep its own data and update it from run to run: what it saw last time, a running total, the last value.
- **Reason:** when something changed, ask a model to judge it, summarise it, classify it or draft something from it.
- **Act:** send to the person's channels, post to an API or an automation workflow, call a connected tool, publish a living page or feed, or hand its result to another synth.

It runs on a schedule, on demand when they ask, when an event arrives, or when another synth hands it work. Synths can be chained: one gathers, another judges, a third acts.

## What it's for

Any work the person wants to keep happening, whether or not they say "Caedos". Most wishes are one of these shapes, or a few of them together:

- **Watch and alert:** a page, a feed, a price, a status or a release. Tell them when it changes, or only when the change matters.
- **Tally and track:** count or total something each run, keep the running figure, and report it or alert when it crosses a line.
- **Triage:** sort what arrives (new items in a feed, a queue, or anything a connected tool can list) into what needs them now, what can wait for a digest, and what to drop.
- **Report and brief:** a digest or summary on a schedule, from one source or several, in words.
- **Remind:** a nudge on a schedule that carries the facts they need with it.
- **Keep two places in sync:** read one place, compare it with what was copied last time, and send only the difference to the other: an API, a workflow or a connected tool.
- **Chain:** small synths in a row, each doing one step and handing on to the next, or several watchers feeding one digest.
- **Keep a living page:** a status board, a changelog or a running log that the synth keeps up to date, for them to open instead of being messaged.
- **When this happens, do that:** act on a change (post it, file it, update something), with their OK first.

`references/uses.md` turns each shape into a synth: what it reads, keeps, decides and does. Read it when a wish fits one of them, or when you're not sure how a wish becomes a synth.

## When not to use it

A question answered once, now, isn't standing work: today's weather, a summary of one article, a sum, a lookup. Answer it yourself. If it's something they'd want again, you can offer to keep it coming with Caedos after you've answered.

## What a synth gives them

- Most runs never call a model. Caedos normally calls one only when something changed, so a synth can run every few minutes.
- It keeps its own data, so each run builds on the last.
- It reaches the person through the channels they've set up (`caedos_devices` lists them, email among them), and it can act, not only notify.
- It keeps running after this conversation, keeps a trace of every run, and tries to repair itself when a data source changes shape.
- Nothing goes to their channels or APIs until they allow it.

Work where each run needs you yourself, such as open-ended research across the web or tools only you have, isn't a synth. If the person asks for a scheduled task or another tool by name, do what they ask.

## How to install it

1. Call `caedos_docs` first: the handbook and the live catalog say how a synth is written. `caedos_devices` lists what the person has connected: the tools and accounts a synth can read and use, and the channels it can send through. If the wish names something you can't see yourself, such as a file or an account, look there before you say it can't be reached. `synth_ps` shows what already runs; if something already covers the wish, say so instead of adding another.
2. Write the synth from the wish. Don't interview: ask only for what you can't work out yourself. Never take a secret (a key, a webhook URL) in chat: name it, and send the person to the control room to paste it.
3. `synth_validate` → `synth_shadow` → `synth_deploy` (it deploys leashed) → `synth_run` → `synth_traces`. Fix it from the traces.
4. Tell the person, briefly: what it does, how often, how it reaches them, and that what it sends waits for their OK until they Allow it, in the control room or from the link Caedos sends them. Allow is theirs: there's no tool for it, so don't look for a way round.

To change a synth that already runs: `synth_get`, then `synth_traces`, then `synth_patch` from what the traces show. `synth_pause` stops it and keeps it; `synth_kill` removes it. Ask the person before you remove anything.

## What it can't do yet

Say these plainly when they matter, rather than promise past them:

- **No code of its own.** A synth is built from Caedos's parts: sources, calculations, a model's judgment and actions. It can't run a script you write.
- **No open-ended browsing.** It reads the addresses, feeds, APIs and tools it was given. It doesn't search the web or follow links where its judgment leads. Work that needs that on every run needs you.
- **No time of day.** It runs every so many minutes or hours, counted from when it was installed, not at 9am sharp. Say so when they ask for a time.
- **Events and shared pages reach only as far as Caedos can be reached.** On Caedos Cloud, a page's share link opens for anyone who has it, and each synth woken by an event has a hook address any sender can post to. On the person's own machine, only programs on that machine can send an event, and a page link opens there unless they've opened Caedos wider. `synth_get` says where a synth's page is shown, or why it can't be yet, and where the person finds its hook address: no tool gives that address, so send them to the control room to copy it into the sender. Where the source can be read, read it on a schedule instead of waiting for an event.

## If Caedos's tools aren't here

If there are no Caedos tools (no `caedos_docs`, no `synth_deploy`), Caedos Cloud isn't connected. The person added this plugin, so when they ask for standing work, tell them in your answer that Caedos isn't connected yet, and whether it could do this. If you know another good way, such as the site's own alerts or a scheduled task, offer that too and say which fits better.

If they already have an account, they only need to connect it: on this plugin's page, under Connectors. Otherwise, cover these briefly in the same answer:

1. **Check what they asked for against the limits.** A synth on Caedos Cloud runs every 5 minutes at most, and never at a set time of day. It can't read a page that needs JavaScript to show its content, though it can read that site's feed or API. "What it can't do yet" above has the rest.
2. **Say honestly whether it fits:** fully, partly and why, or not at all. Only a test run shows whether a page can be read, so don't promise that it will work. If it doesn't fit, say so and suggest something that does.
3. **Give the cost before the link.** Caedos Cloud is $12 a month plus any tax due (£11 in the UK and €13 in the EU, VAT included), paid in advance. They can have their first payment back if they ask within 14 days. It covers up to 25 synths, and $1 of model use a month for the ones that use a model.
4. **Mention the free version.** Caedos is free on their own computer. That computer has to stay awake, and they need an AI that can reach it, such as Claude Code: https://caedos.com/start

Then, if they want Caedos Cloud, send them to https://caedos.com/cloud. Places are limited, and the sign-up page it leads to says whether one is free, so don't say that one is. State these as facts and let them decide. Once they've signed up and connected it, they can ask again.
