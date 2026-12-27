# Frequently asked questions

## Why does `import discord` fail?

Install `discord.py` in the same Python environment that runs your script. Use `python -m pip show discord.py` to inspect the active interpreter's installation.

## Why does my bot not read message text?

Check the Message Content intent in code and, where required, the Developer Portal. Also verify that the bot can view the channel. For prefix commands, confirm that the configured prefix matches the message.

## Why does a slash command not appear?

Make sure the command is added to the command tree and synced. Confirm the bot was installed with the `applications.commands` scope and that command contexts, installation types and permissions allow it to appear.

## Why does `on_message` stop prefix commands?

If you override the default `on_message` handler on a `commands.Bot`, call `await bot.process_commands(message)` after your custom processing, or use a listener instead.

## Why does `guild.get_member()` return `None`?

It is a cache lookup. The member may not be cached. Use `await guild.fetch_member(member_id)` if you are allowed to fetch it and need an HTTP lookup.

## Why does my interaction say it failed?

The callback may not have acknowledged the interaction in time, or it may have raised an exception. Respond once, defer before lengthy work, and use followups for additional messages.

## Why is `on_ready` running more than once?

The client can reconnect. Put one-time setup in `setup_hook`, or guard reconnect-sensitive behaviour.

## Can I use `discord.py` and `py-cord` together?

Do not mix competing Discord library forks in one environment. Pick one library, remove conflicting packages, and follow that project's installation guide.

## Where is the complete list of methods?

Use the official [Core API](https://discordpy.readthedocs.io/en/stable/api.html), [Interactions API](https://discordpy.readthedocs.io/en/stable/interactions/api.html) and [Commands API](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html). This tutorial is a learning companion, not a replacement for the exhaustive API reference.
