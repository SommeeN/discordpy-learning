# Presence and activities

A bot can set its own presence to show a status or activity. Reading other users' presences is a separate gateway feature and may require the privileged Presence intent.

## Set the bot's activity

```python
await bot.change_presence(
    status=discord.Status.online,
    activity=discord.Game(name="with discord.py"),
)
```

Other activity classes include streaming, listening and watching activities. Their fields and requirements differ; use the official API reference for supported values.

## Set presence after startup

Call `change_presence` from an asynchronous context after the client is ready. Avoid frequently changing it; unnecessary updates create noise and may encounter API limits.

## Presence intent

`intents.presences = True` requests presence update events for other members. This is not required merely to set your own bot activity.

## Listen for a change

```python
@bot.event
async def on_presence_update(before, after):
    print(f"Presence changed for {after}")
```

This event requires the applicable intent and depends on guild/member availability.

Reference: [Client.change_presence](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.change_presence) · [Activity](https://discordpy.readthedocs.io/en/stable/api.html#discord.Activity).
