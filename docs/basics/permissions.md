# Permissions

Permissions control what a bot or member can do in a guild or channel. A command can be correctly written and still fail because the bot lacks permission.

## Check a member's guild permissions

```python
@bot.command()
async def can_manage(ctx):
    if ctx.guild is None:
        await ctx.send("Use this command in a server.")
        return

    if ctx.author.guild_permissions.manage_messages:
        await ctx.send("You can manage messages.")
    else:
        await ctx.send("You cannot manage messages.")
```

## Check the bot's permissions

```python
permissions = ctx.channel.permissions_for(ctx.guild.me)
if not permissions.send_messages:
    return
```

In code that supports newer member APIs, use the bot's guild member object supplied by the guild. Channel permission overwrites can change the effective permissions from the guild-level role permissions.

## Permission decorators

The commands extension provides checks such as:

```python
from discord.ext import commands

@bot.command()
@commands.has_permissions(manage_messages=True)
async def clear(ctx, amount: int):
    ...
```

This checks the invoking member's permissions. It does not automatically guarantee that the bot itself has the permissions required to carry out the operation.

## Least privilege

Only request permissions your features need. Do not ask for Administrator just to avoid diagnosing permission failures. Check the channel-specific permission state and handle `discord.Forbidden` gracefully.

Reference: [Permissions](https://discordpy.readthedocs.io/en/stable/api.html#discord.Permissions) · [PermissionOverwrite](https://discordpy.readthedocs.io/en/stable/api.html#discord.PermissionOverwrite).
