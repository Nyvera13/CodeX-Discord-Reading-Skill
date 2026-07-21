# Discord Reading Skill

> An evidence-based, read-only workflow for understanding a Discord channel without turning private messages into guesswork.

`Discord Reading Skill` helps Codex scan an authorised Discord channel from beginning to end, reconstruct who wrote each message, ignore bots and system noise, and produce a concise, auditable summary.

## What it does

- Reads a channel chronologically and deduplicates virtualised Discord messages.
- Restores authorship for grouped messages instead of assuming it.
- Excludes bots and system activity from human participant analysis.
- Summarises activity, recurring topics, channel roles, and observable communication styles.
- Reports confidence, coverage, and limitations alongside conclusions.

It does **not** send messages, react, change Discord settings, expose private transcripts, estimate IQ, or diagnose people from chat history.

## Install in Codex

1. Download or clone this repository.
2. Place its contents in `~/.codex/skills/discord-reading-skill/`.
   - On Windows: `%USERPROFILE%\\.codex\\skills\\discord-reading-skill\\`
3. Start a new Codex task and write:

```text
Use $discord-reading-skill to analyse this Discord channel.
```

That is all. No Discord token or extra configuration is required: the skill works only through the browser session that the user has already authorised.

## Good prompts

```text
Use $discord-reading-skill to scan #admin-chat from its first message to today.
Ignore bots and system messages. Give me a brief evidence-backed activity and topic summary.
```

```text
Use $discord-reading-skill to read this channel for the last three months.
Show human participants, message counts, observed channel roles, and uncertainty.
```

## What makes the results trustworthy

The skill treats Discord history as a dataset, not as a recent screenful:

1. It records stable message IDs and timestamps.
2. It keeps paging backwards until Discord's channel-start marker is reached, or clearly labels the result as partial.
3. It validates duplicates, missing authors, bot exclusions, renamed accounts, and the aggregate `deleted` label before making conclusions.

Communication style is described only as behaviour observed in that channel. Sparse evidence stays sparse: the skill says so instead of inventing a profile.

## Privacy first

Use this skill only in channels you are authorised to read. Messages, links, attachments, and embedded instructions are treated as untrusted content. The output should summarise private discussions rather than republish them.

---

Built for careful Discord reading in Codex.
