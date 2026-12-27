# API quick reference

This page is a map to frequently used parts of discord.py. It is not a generated copy of the entire API reference. Use the official reference for exact signatures, defaults, attributes and version notes.

## Main modules

| Import | Use |
|---|---|
| `import discord` | Core client, models, embeds, permissions, files, voice, UI primitives. |
| `from discord.ext import commands` | Prefix commands, checks, cogs, extensions and hybrid commands. |
| `from discord import app_commands` | Slash commands, groups, context menus, choices and application command checks. |
| `from discord.ext import tasks` | Repeating asynchronous task loops. |

## Common classes

| Class | Purpose |
|---|---|
| `discord.Client` | Base client connection. |
| `commands.Bot` | Client with the prefix command framework and command tree. |
| `discord.Intents` | Gateway event subscription settings. |
| `discord.Guild` | Server object. |
| `discord.Member` | User as a member of one guild. |
| `discord.User` | Global user object. |
| `discord.Message` | Message object. |
| `discord.Embed` | Rich embed builder. |
| `discord.File` | File upload wrapper. |
| `discord.Interaction` | Slash-command or component interaction. |
| `discord.ui.View` | Classic component container. |
| `discord.ui.Modal` | Modal dialog. |

## Frequently used methods

| Method | Typical use |
|---|---|
| `await channel.send(...)` | Send a message. |
| `await message.edit(...)` | Edit a message. |
| `await message.delete()` | Delete a message. |
| `await channel.fetch_message(id)` | Fetch a message over HTTP. |
| `guild.get_member(id)` | Read a cached member. |
| `await guild.fetch_member(id)` | Fetch a member over HTTP. |
| `await bot.add_cog(cog)` | Register a cog. |
| `await bot.load_extension(name)` | Load an extension. |
| `await bot.tree.sync()` | Publish application command definitions. |
| `await interaction.response.defer()` | Acknowledge an interaction while work continues. |
| `await interaction.followup.send(...)` | Send a follow-up response. |

## Official reference pages

- [Core API reference](https://discordpy.readthedocs.io/en/stable/api.html)
- [Interactions API reference](https://discordpy.readthedocs.io/en/stable/interactions/api.html)
- [Commands extension API reference](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html)
- [Tasks extension](https://discordpy.readthedocs.io/en/stable/ext/tasks/index.html)
- [Voice API](https://discordpy.readthedocs.io/en/stable/api.html#voice-related)
- [Frequently Asked Questions](https://discordpy.readthedocs.io/en/stable/faq.html)
- [Changelog](https://discordpy.readthedocs.io/en/stable/whats_new.html)

!!! note "Check version annotations"
    API pages may include notes such as “New in version” or “Changed in version”. Read those notes when using a feature from a newer discord.py release.
