# What a synth can be: the shapes

Each shape below is a way a wish becomes a synth: what it **reads**, what it **keeps** between runs, what **decides** whether anything happens, and what it **does**. The names in backticks are Caedos's parts. `caedos_docs` has each one's settings (pass its name as the topic) and a full example. These are patterns, not templates: a real wish often combines two or three.

Every synth runs in the same order: read, calculate, check whether anything changed, reason only if it did, act, keep. Most runs stop at the check, and cost nothing.

## Watch and alert

*"Tell me when this page, price, release or status changes."*

- **Reads:** the page (`dom_scrape`), a feed (`rss_read`), or an API (`rest_api`, `http_fetch`).
- **Keeps:** what it saw last time.
- **Decides:** `fast_path_diff` fires when it differs, `fast_path_new_items` when something new appears, `fast_path_threshold` when a number crosses a line, and `fast_path_regex` when a pattern turns up.
- **Does:** sends the change through one of their channels, named by id from `caedos_devices`.
- **Mind:** narrow what it reads to the part that matters (`extract`, `filter`), or every timestamp and counter on the page looks like a change. Some pages differ on every fetch (a fresh token in each link, an address the site rewrites), so compare a field, or the page's text (`dom_scrape` with a selector), never a whole HTML body. `synth_shadow` fetches twice and says when an answer changed in between.

## Alert only when it matters

*"Only tell me if the change is important."*

The same as watch and alert, with one more step: when the check fires, `llm_reason` answers a question you write ("Is this a real change in terms or just wording?") in fields you define, such as a yes or no, a reason and a one-line summary. The action runs only on yes. The model runs only on runs where something changed, never on the quiet ones.

## Tally and track

*"Count how many new items each day." "Keep a running total." "Tell me when it passes 100."*

- **Reads:** whatever holds the items or the numbers.
- **Calculates:** `count_matches`, `filter`, `aggregate` (sum, average, minimum, maximum, count) and `compute` for arithmetic, such as adding today's count to the running total.
- **Keeps:** the running figure, with `write_state`.
- **Decides:** `fast_path_threshold` for a line to cross, or `fast_path_diff` to report whenever the figure moves.
- **Mind:** never let the model do arithmetic: a model's total looks right and often isn't. `compute` does the sums; the model, if there is one, only puts them into words. On its first run there's no running total yet, so seed it then.

## Triage

*"Go through what comes in and tell me what needs me."*

- **Reads:** the stream of incoming items: a feed, an API's list, a connected tool's list (`mcp_source`).
- **Keeps:** which items it has already seen, so each one is judged once.
- **Decides:** `fast_path_new_items` passes only the new ones, and `llm_reason` sorts them into what needs the person now, what can wait, and what to drop, by rules they gave in the wish.
- **Does:** sends the urgent ones right away, and keeps the rest for a digest or a living page.
- **Mind:** `filter` and `sort` first, so the model sees a short list, not the whole stream.

## Report and brief

*"Every morning, give me a summary of ..."*

- **Reads:** one source or several.
- **Calculates:** `filter`, `sort` and `extract` cut it down to what goes in the brief; `format` lays it out.
- **Decides:** `fast_path_always` if a brief is wanted on every run, or `fast_path_diff` to skip the runs when nothing changed.
- **Does:** `llm_reason` writes the brief, and it goes to a channel or onto a living page.
- **Mind:** a brief on every run pays for the model on every run. Ask whether quiet runs need a brief at all.

## Remind

*"Remind me every week to ..., with the latest numbers."*

- **Runs:** on a schedule, every so many hours or days. It has no time of day: a weekly reminder comes a week after the last, counted from when it was installed.
- **Reads:** whatever facts make the reminder useful, if any.
- **Decides:** `fast_path_always`: the schedule is the reason to send.
- **Does:** sends the reminder with the facts in it (`format`).

## Keep two places in sync

*"When something is added there, add it here too."*

- **Reads:** the source place.
- **Keeps:** what it has already copied.
- **Decides:** `fast_path_new_items` or `fast_path_diff` finds what's new or different since the last copy.
- **Does:** writes only that to the other place: an API (`post_to_api`), a connected tool (`mcp_action`), or the person's automation workflow, which can reach the places Caedos has no direct way into.
- **Mind:** one synth copies one way. Every write waits for the person's OK until they Allow the synth.

## Chain synths

*"Watch these five things and send me one digest." "When this one finds something, have another one look into it."*

- The first synth does its step and hands the result on with `publish_signal`, on a topic you name.
- The next one starts when that topic arrives (a signal trigger) and reads it with `signal_subscribe`. A signal is its reason to run, so its check is `fast_path_always`.
- A digest synth can instead run on a schedule and collect every signal since its last run.
- **Mind:** several small synths are easier to prove and repair than one large one. Name the topic and the fields the same in both synths: a subscriber shadowed before its publisher has run sees an empty bus, and that's not a fault.

## Keep a living page

*"Keep a page with the current status of ..." "Keep a log of every change."*

- **Does:** `publish_page`, instead of or as well as sending. Replace mode keeps one page up to date; append mode adds a post each time, like a changelog, and also serves it as a feed.
- **Mind:** the page is private until the person makes a link for it in the control room, and the link opens wherever their Caedos can be reached: on Caedos Cloud, for anyone who has it; on their own machine, that machine alone unless they've opened it wider. `synth_get` says if a link can't be made yet. Never put a secret on it.

## When this happens, do that

*"When X happens, post it / file it / update Y."*

- Any of the shapes above, ending in an action that changes something in the world: `post_to_api`, `mcp_action`, or a send through a channel.
- **Mind:** it deploys leashed. Every action waits for the person's OK, and once they Allow the synth, it acts on its own from then on. Say so when you install it.

## On demand

*"Set up something I can run whenever I want."*

- A manual trigger: it never runs by itself. It runs when the person presses Run now in the control room, or when you call `synth_run` in a later conversation.
- Useful for a report they ask for now and then, or a step they want to check before it runs.

## Not a synth

- **A question answered once, now.** Answer it yourself.
- **Open-ended research:** searching the web, deciding where to look next, following links. A synth reads the sources it was given, so that work needs an assistant on every run.
- **Custom code.** A synth is built from Caedos's parts and can't run a script.
- **Waiting for a sender who can't reach it.** An event has to be posted to an address the sender can reach. On Caedos Cloud each synth woken by an event has a hook address, which the person copies from the control room into the sender; on their own machine, only programs on that machine can post to it. Where the sender can't reach it, read the source on a schedule instead.
