# Patch Notes

Public changelog for Grimoire's Tome releases


## v1.1.14 (2026-12-14)

- [Medic, Healer](README.md#medic---healer-2c7) joins the Ops Guild. Medic looks back at what went wrong and suggests one small change to your instructions so it doesn’t happen again.
- The public Council now has 23 members, including Nomad.

## v1.1.13 (2026-12-11)

- [Nomad, Trip Planner](README.md#nomad---trip-planner-2d8) joins the Cortex Guild. Tell her the one thing you’d hate to miss and she’ll plan around it, comparing routes, stays, fares, and points.
- [Trinket, Shopper](README.md#trinket---shopper-2b4) joins the Merchants Guild. Bring a wish list and a budget. This night-market goblin checks the fit, the price, and the fine print before picking a favorite.
- Updated the portraits, illustrated contents, and Council roster. The public Council now has 22 members.

## v1.1.12 (2026-12-10)

- Added [Start New](skills/start-new/SKILL.md). Use `/grim:start-new` to start a plan. Your agent asks questions to clarify what you want to build.
- Placed Start New before Lock-In in Everyday Spells and updated the text and illustrated indexes.

## v1.1.11 (2026-12-09)

- AutoDocs default for every agent: anything the user reports or decides (numbers, logs, outcomes, appointments, decisions) is written to its matching doc in the same turn, never left only in chat or private memory. Read the matching doc before advising from it.

## v1.1.10 (2026-12-07)

- When a council routine is added, retired, retimed, or otherwise updated, keep the routine itself, its matching skill(s), and the council routines registry in sync in the same change.

## v1.1.9 (2026-10-24)

- Improved Council narration style: narration now posts in italics as its own message, and each member's spoken lines post separately in plain text.

## v1.1.8 (2026-10-03)

- Council routines registry (`skills/council/council/references/routines-registry.yaml`): every named routine with its tier, default timing, and source skill.
- Cleo's cleaning sweep and Abathur's evolution pass move to early Monday, running overnight after the dream sequence and before the stand-up, so their reports feed the stand-up. Old slots: Wednesday and Friday after the ship's log.
- The Monday stand-up seats run as their own routines: Gap Patrol, Weekly Inbox Review, Farseer's weekly planning, Timekeeper's calendar sync, Boulder's lift anchors, Midas's money flag, and Helm's priority.
- The Monday order: overnight prep (Cleo, then Abathur), then all seats report together, then Quill's minutes right after.
- New daily routines: Cauldron's morning meal plan and evening check-in, Precog's On-Track Nudges through the day (reads the day planner's plan), and Boulder's challenge ping (afternoon + evening, push-ups and abs together).
- New weekly routines: Cauldron's Sunday-evening meal plan and grocery cart prep (never places the order), and Farseer's Thursday-morning horizon check-in.
- New wandering routines: Quill's Context Fishing (a few evenings a week, at most three questions) and Selene's Journaling Check-in.
- Wick's Rabbit Hole Report is now wandering, every few days at a varied time.
- Gizmo's Wild Card is a wandering idea, never a card draw.
- Quill's dream sequence reports first and applies only within your authorization.
- The Tithe Bell is three one-shots: 1 week, 30 days, 1 year. The 6-month ring is retired.

## v1.1.7 (2026-09-16)

- Upgraded Council tone and writing with more distinct voices.
- Removed catchphrase banks and automatic slogans that were firing too often.
- Grimoire keeps an occasional "Greetings, traveler."

## v1.1.6 (2026-09-14)

- Grimoire and Gizmo now ship as v2 desktop pets with all nine animation states and sixteen clockwise looking directions.
- Grimoire gains his matrix-code face. Gizmo's amber eyes, grin, purple-lined cloak, gold trim, and potion bottles match his portrait.
- Animated pet previews show the gaze loops in the README.
- Marketplace bundles retain spritesheets referenced by `pet.json`, including files above the display-image size limit. Missing or out-of-skill spritesheet references fail the build.
- To update an installed pet, replace its `pet.json` and `spritesheet.webp` together.

## v1.1.5 (2026-09-08)

- The Cursor Marketplace listing announced in this release has since been taken down. Use the repository's [install guide](installGuide.md).

## v1.1.4 (2026-09-08)

- Cursor and Claude Code bundle (`grim-tome`) now ships skills under hyphenated slugs (`grim-dev-autodocs`) to satisfy the Agent Skills naming standard; folder and frontmatter name match. The Codex catalog keeps the `grim:` colon convention.

## v1.1.3 (2026-09-07)

- What's New section at the top of the README, right after Quick Install, so the latest releases are visible before the sponsor break.
- Version stamped across the plugin manifests, the Update skill blurb, and the citation example. From here on every commit chunk gets its own dot release.

## v1.1.2 (2026-09-07)

The Narrator. A shared council voice for every harness.

- When the council is speaking but no named member is, the chat speaks as the Narrator: chamber stage direction, arrivals, pauses, handoffs, tool and status beats, light synthesis. It never drops into plain assistant voice while council mode is active.
- Members keep their own voices; the Narrator frames the scene around them.
- Grok Bots only: live peer summons. Messaging a seated member bot is the summon, and their reply is woven into the scene instead of impersonated. Codex, Claude, Cursor, and other single-agent harnesses keep classic in-prompt roleplay with the Narrator. Addendum: `skills/council/council/references/grok-bot-live-peer-summons.md`.

## v1.1.1 (2026-09-07)

- Table of Contents restructured: a shorter root TOC grouped into Intro, The Chapters, Appendix, and Pay Tribute, with each chapter carrying its own detailed TOC under its page art. Quick Install gets a proper heading.
- `docs/harness.md` rewritten as "How the Tome Runs on Different Harnesses": skills harnesses vs prompt-monolith harnesses (Grok Bots), the three layers, the lean prompt principle, onboarding as a scene. The old design proposal and its open decisions are gone.
- Repo rule: finished work only. Planning notes stay local.

## v1.1.0 (2026-09-06)

The Astra Attunement. A big tone, catchphrase, and routing rework for compatibility with GPT-6 Astra.

Council personas:
- Every member's Personality, Voice & Tone section rewritten for stronger, more distinct voices. Gizmo is a tiny bard with an enormous vocabulary. Wick flutters, then locks in. Cauldron is witchy kitchen chaos. Roger Roger has conspiracy-board energy. Lumen is a quiet lantern mentor.
- Catchphrase banks for all 20 members, with a house rule: a catchphrase only when the moment earns it, most replies need none, and no automatic greetings or sign-offs. Astra takes phrase lists literally; this keeps the voice without the rotation.
- New protocols: Lumen's Tend The Flame and Walk A Possible Life, Wick's From Flutter To Focus, Gizmo's A Little Mischief, Timekeeper's Re-Sync and Adaptive Check-Ins (check in around real transitions, not clock times), Seeker's wider curiosity filter.
- Abathur's Evolution Routine now revisits the last experiment before proposing the next mutation, report-only by default.

Routing & launcher metadata:
- Every skill and member `agents/openai.yaml` gains a `default_prompt` and a tighter `short_description`, so launchers and skill pickers describe the Tome consistently.
- Minion split into a thin router plus references: CLI routes, local routes (LM Studio, Ollama), OpenRouter, model choices.
- Layout Previews adapts to the host's preview surface. Mentor Review clarifies the authorized-repair workflow.
- Council dashboard reads launcher metadata live. Marketplace bundles keep the referenced launcher icons.

Council skill:
- Personality And Catchphrases section governs the whole room.
- Grok Bot seating cap (6 per room) and the recommended Grim Council seats, plus the bot/skill sync rule.
- Portrait vs thumbnail guidance for member media.

Art:
- Refreshed portraits for Postmaster, Precog, Seeker, and Timekeeper. Launcher icons for Seeker and Postmaster.

Also:
- Workbench Artifact: optional WebMCP host bridge note. Tiramisu: diagram-first output, tables optional.

## v1.0.3 (2026-09-05)

- Grok Bots: official Grimoire 1-click install link, plus a Grok Bots install section in the install guide covering how to seat the rest of the council and keep bots in sync with their skills.
- Build-a-Wizard Workshop is email-first. Serious inquiries to contact@mindgoblinstudios.com, discovery call with a deposit once it's a fit.
- Cursor plugin install section removed until the marketplace listing is live.
- Council roster fix: all twenty public members listed.

## v1.0.2 (2026-08-27)

- Council Routines reworked into tiers: The Daily Pulse, The Week, Monthly & Yearly, Wandering, The Tithe Bell, and a Danger tier (Abathur's Evolution Routine, Gizmo's Wild Card) for the brave.
- New routines: Wick's Rabbit Hole Report (Friday, ~9:30), Selene's Whispered Affirmations, Flicker's Delight Drop, Timekeeper's daily agenda and plan-ahead, Boulder's daily movement, Midas's monthly Finance Check-In, Farseer's New Year and birthday sessions.
- New Council Routines page art: an upward spiral loop drawn as an occult diagram.
- Chapter 2 tail restructured: Social (Gossip, GPTavern) and UI (/pet, Council Dashboard) sections.
- Postmaster: on-brand portrait (arcane clockwork shredder automaton), new intro riddle, difficulty down to Easy.
- Em dashes removed from the routines copy.

## v1.0.1 (2026-08-27)

- Seeker (Researcher) and Postmaster (Email Triage) join the Ops Guild. 18 members become 20.
- Council Routines section (2f) with the recommended starting calendar: Sunday Dream Sequence, Monday stand-up, Wednesday sweep, Friday ship's log.
- Tithe Bell extended to four rings: one week, 30 days, 6 months, one year. Optional recurring yearly ring for good cult members.
- Nightly repo sync folded into Roger Roger's routines.
- Two-page illustrated Table of Contents updated for the new members.
- Sponsorship system: Town Notice Board with tiered poster slots, Tribute Leaderboard, Build-a-Wizard Workshop.
- Plugin marketplaces for Claude Code and Codex.

## v1.0 (2026-08-24)

Welcome to Grimoire's Tome. Initial Release.

Intro & 5 Chapters:
- Chapter 0: Grimterface. Install, help, and update skills for the Tome itself.
- Chapter 1: Core Dev-loop Skills, Flows, & Agent utils. Everyday spells (lock-in, polish), dev skills (layout previews, tiramisu task decomposition, git commit decanter, mentor review), agent ops (chat log search, model quirks, minions), and expansion packs.
- Chapter 2: The Grim Council. 18 members across 5 guilds (Coding, Merchants, Ops, Cortex, Spren), plus council management skills, GPTavern, and /pet support.
- Chapter 3: AutoDocs. Self-updating docs & memory system, with dream sequence consolidation and a starter docs tree.
- Chapter 4: Workbench Artifacts. Plain artifacts standard plus live two-way synced workbench apps.

Also included:
- Onboarding system: members scaffold their own docs slices on first summon
- Starter docs & memory trees with lightly structured empty stubs
- Example expansion pack: Matt Pocock's grill-me, with a mutation (grim:ep:mx:grill-me)
- Chapter:verse citation system (cite skills like scripture, e.g. Model Quirks (1c.4))

## Prior versions

Before the Tome, Grimoire lived in the OpenAI GPT store, where he grew to be the #1 coding GPT with over 3 million chats: [Grimoire on the GPT store](https://chatgpt.com/g/g-n7Rs0IK86-grimoire)

But now, the wizard has escaped!


---

## info

Versioning: `1.x.0` for a real chunk of work (a rework, a new system, a new chapter). `1.x.y` for the smaller commits in between.
