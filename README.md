# Discord Lore Keeper

Turns chat history into a server wiki of inside jokes, legendary moments and traditions.

A skill for Claude. It works with pasted or exported text, so no bot is required.

**Created by [infamouskun](https://linktr.ee/infamouskun)**

## Features

- Writes a quick guide for new members
- Records each joke's origin and how it is used now
- Flags entries that need a member's approval

## Install

### Claude on the web or desktop

1. Download [discord-lore-keeper.zip](discord-lore-keeper.zip) from this repository. Do not unzip it.
2. In Claude, open **Plugins › Add › Upload plugin** and choose the file. Some organizations show **Customize › Skills** instead.
3. Turn the skill on.

### Claude Code

Unzip `discord-lore-keeper.zip` into `~/.claude/skills/`.

## What's new in 1.1.0

- Reads text copied from Discord correctly, including grouped messages, server tags and edits
- Keeps approval notes off the public page and leaves out jokes that grew from painful moments
- Output fits Discord: no tables, and long text is split at the 2,000-character limit

## Try it

> Turn these messages into a lore page for our server.

Then paste the messages, notes or rules you want Claude to work from.

## Responsible use

- Ask members before publishing their messages or jokes about them.
- Share only messages you are allowed to share, and remove private details first.

This is an independent project. It is not affiliated with or endorsed by Discord or Anthropic.

## Links

More from the creator: [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
