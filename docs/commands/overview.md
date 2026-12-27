# Prefix commands

The `discord.ext.commands` extension adds a command framework on top of a Discord client. A prefix command is invoked by sending a message such as `!hello`.

## Create a bot with a prefix

```python
from discord.ext import commands
import discord

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.command()
async def hello(ctx):
    await ctx.send(f"Hello, {ctx.author.mention}!")

bot.run("TOKEN_FROM_ENVIRONMENT")
```

Message Content intent requirements apply to most ordinary prefix-command parsing. Enable and request the intent only when needed.

## What is `ctx`?

The first parameter of a prefix command callback is conventionally named `ctx`. It is a `commands.Context` object. It contains information about the invocation and helper methods such as `ctx.send()`.

Useful properties include `ctx.author`, `ctx.guild`, `ctx.channel`, `ctx.message`, `ctx.command` and `ctx.prefix`.

## Command names and aliases

```python
@bot.command(name="goodbye", aliases=["bye", "later"])
async def farewell(ctx):
    await ctx.send("See you later!")
```

## Avoid overriding command processing

If you add your own `on_message` event to a `commands.Bot`, command parsing does not happen automatically after your callback unless you call:

```python
await bot.process_commands(message)
```

Often the simplest solution is to use a listener (`@bot.listen()`) when you want to observe messages without replacing the default event handler.

Next: [Arguments and Converters](arguments.md).
