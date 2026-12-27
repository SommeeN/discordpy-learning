# Reactions

Reactions are emoji attached to a message. Use the `Message` methods to add or remove them.

## Add a reaction

```python
@bot.command()
async def vote(ctx):
    message = await ctx.send("React with your choice!")
    await message.add_reaction("👍")
    await message.add_reaction("👎")
```

## Listen for a reaction event

```python
@bot.event
async def on_reaction_add(reaction, user):
    if user.bot:
        return

    if str(reaction.emoji) == "👍":
        print(f"{user} approved message {reaction.message.id}")
```

The relevant reaction intent must be enabled. The reaction event may not contain a fully cached member object, especially for uncached users; use the event payload variants when you need raw gateway data without cache assumptions.

## Remove a reaction

```python
await message.remove_reaction("👍", member)
```

The bot needs the relevant permissions. Removing another user's reaction generally requires Manage Messages, while removing the bot's own reaction has different requirements.

## Raw reaction events

`on_raw_reaction_add` and `on_raw_reaction_remove` are useful when the message is not in the message cache. They provide a payload containing IDs and emoji data. Fetch the message or channel only when you need more information.

Reference: [Reaction](https://discordpy.readthedocs.io/en/stable/api.html#discord.Reaction) · [RawReactionActionEvent](https://discordpy.readthedocs.io/en/stable/api.html#discord.RawReactionActionEvent).
