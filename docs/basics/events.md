# Events

Events are callbacks that discord.py calls when something happens. Event methods are usually `async def` functions.

## Listen for an event

With `commands.Bot`, use the `@bot.event` decorator:

```python
@bot.event
async def on_ready():
    print(f"Ready as {bot.user}")
```

With a custom client class, define methods such as `on_ready` directly on the class.

## Common events

| Event | What it indicates |
|---|---|
| `on_ready()` | The client has completed startup and is ready. |
| `on_message(message)` | A message was created and is visible to the client. |
| `on_member_join(member)` | A member joined a guild; member intent requirements apply. |
| `on_member_remove(member)` | A member left or was removed; cache and intent conditions apply. |
| `on_message_edit(before, after)` | A message was edited. |
| `on_reaction_add(reaction, user)` | A reaction was added. |
| `on_voice_state_update(member, before, after)` | A member's voice state changed. |

Event availability depends on intents, permissions, cache state and Discord's event rules.

## Event names are exact

`on_ready` is an event name. A method named `ready()` is just an ordinary Python method and will not be called automatically.

## Avoid heavy startup logic in `on_ready`

`on_ready` can run again after reconnecting. Use `setup_hook` for one-time asynchronous initialization such as loading extensions or creating a background task.

## Global event error handling

An exception inside an event callback is normally reported through the client's event error handling path. Add logging so exceptions do not disappear in a production process.

See: [Client API](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client) and [event reference](https://discordpy.readthedocs.io/en/stable/api.html#event-reference).
