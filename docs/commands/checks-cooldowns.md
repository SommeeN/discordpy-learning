# Checks and cooldowns

Checks decide whether a command should run. Cooldowns limit how often a command can be used.

## Permission check

```python
@bot.command()
@commands.has_permissions(manage_messages=True)
async def purge(ctx, amount: int):
    await ctx.channel.purge(limit=amount + 1)
```

This checks the caller's guild permissions. You should also check that the bot has permission to manage messages and that the channel supports the operation.

## Restrict to one guild

```python
@bot.command()
@commands.guild_only()
async def server_only(ctx):
    await ctx.send("This command only works in a server.")
```

## Cooldown

```python
@bot.command()
@commands.cooldown(rate=2, per=10, type=commands.BucketType.user)
async def limited(ctx):
    await ctx.send("You can use this twice every ten seconds.")
```

The cooldown bucket can be per user, guild, channel or other supported scope. Choose a scope that fits the command.

## Custom checks

```python
async def is_owner(ctx):
    return await ctx.bot.is_owner(ctx.author)

@bot.command()
@commands.check(is_owner)
async def shutdown(ctx):
    await ctx.send("Owner-only command.")
```

A failed check raises a command error. Handle it in a local or global error handler.

!!! warning "Checks are not a replacement for server-side permissions"
    Always validate authorization in the bot. Never trust a user ID, role name or permission claim supplied in command text.

Reference: [Checks](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#checks) · [Cooldown](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Cooldown).
