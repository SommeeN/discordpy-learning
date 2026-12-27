# Common bot patterns

These patterns are useful building blocks for real projects.

## Configuration per guild

Store server settings in a database with `guild_id` as a key. Do not store settings only in memory if they must survive a restart.

## Welcome message

```python
@bot.event
async def on_member_join(member):
    channel = member.guild.system_channel
    if channel is not None:
        await channel.send(f"Welcome, {member.mention}!")
```

This requires the appropriate member intent and channel permissions.

## Simple latency command

```python
@bot.command()
async def latency(ctx):
    await ctx.send(f"Gateway latency: {ctx.bot.latency * 1000:.0f} ms")
```

Gateway latency is not a complete measure of application health or HTTP API latency.

## Paginate long output

Do not send hundreds of messages for one command. Use a small number of embeds, a button-driven view, or a select menu to navigate pages. Keep component callbacks responsive and validate who can operate the view.

## Database work

Use an async database driver when called from async callbacks. Parameterize SQL values and create database indexes for common lookups. Never block the event loop with a synchronous network request.

## Separate business logic from Discord callbacks

Keep calculation and database logic in normal Python functions or service classes. Event and command callbacks should parse input, call the service, and format the result. This makes logic easier to test without a live Discord connection.
