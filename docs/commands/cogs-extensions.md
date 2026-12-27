# Cogs and extensions

A **cog** groups related commands, listeners and application commands into a class. An **extension** is a Python module that can be loaded, unloaded or reloaded by the bot.

## Create `cogs/greetings.py`

```python
from discord.ext import commands

class Greetings(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @commands.command()
    async def hello(self, ctx):
        await ctx.send(f"Hello, {ctx.author.mention}!")

    @commands.Cog.listener()
    async def on_member_join(self, member):
        channel = member.guild.system_channel
        if channel is not None:
            await channel.send(f"Welcome, {member.mention}!")

async def setup(bot: commands.Bot):
    await bot.add_cog(Greetings(bot))
```

The `setup` function is asynchronous in modern discord.py extensions.

## Load the extension

```python
class MyBot(commands.Bot):
    async def setup_hook(self):
        await self.load_extension("cogs.greetings")
```

Make sure `cogs/` is a Python package by adding an `__init__.py` file.

## Reload during development

```python
await bot.reload_extension("cogs.greetings")
```

Reloading can help during development, but production code should handle extension setup errors and avoid losing important in-memory state.

## Why use cogs?

- Keep features separated by purpose.
- Share dependencies through the cog constructor.
- Group event listeners and commands together.
- Make testing and maintenance easier.

Reference: [Cogs](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#cogs) · [Extensions](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html).
