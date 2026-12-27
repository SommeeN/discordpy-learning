# Logging and debugging

Use Python's logging module instead of relying only on `print`. Logs help diagnose startup problems, gateway reconnects and exceptions.

## Enable discord.py logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)

logger = logging.getLogger("mybot")
```

`bot.run(TOKEN)` can configure the library's logging for many common setups. For custom deployment and logging configuration, read the official [Setting Up Logging](https://discordpy.readthedocs.io/en/stable/logging.html) guide.

## Log your own callbacks

```python
@bot.event
async def on_ready():
    logger.info("Connected as %s", bot.user)
```

Avoid logging tokens, private user content or other sensitive data.

## Common errors

| Error or symptom | Likely cause |
|---|---|
| `PrivilegedIntentsRequired` | A privileged intent is requested in code but not enabled or approved in the Developer Portal. |
| `Forbidden` | The bot lacks permission for an operation. |
| `NotFound` | The referenced channel, message, member or other resource no longer exists or cannot be accessed. |
| `Unknown interaction` | The interaction acknowledgement deadline or token lifetime was exceeded, or the interaction is otherwise invalid. |
| `This interaction failed` | The callback did not respond/defer in time or raised an unhandled exception. |
| Prefix command never runs | Message Content intent is missing, the prefix is wrong, or a custom `on_message` forgot `process_commands`. |
| Slash command is missing | The command tree was not synced, the bot lacks the application command scope, or command context/installation settings exclude where it is used. |
| `coroutine was never awaited` | An asynchronous method was called without `await` or scheduling. |
| Import error | The running interpreter is not the one where discord.py was installed. |

## Debug systematically

1. Read the full traceback from the first failing line.
2. Print or log the type and value of relevant objects.
3. Check the active Python interpreter and installed package version.
4. Confirm intents in code and the Developer Portal.
5. Confirm the bot's role and channel permissions.
6. Reproduce with a small isolated example.

## Report a library bug

First verify the behaviour against the current official docs and check the issue tracker for an existing report. Include a minimal reproducible example and remove all tokens or private server data.
