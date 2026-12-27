# Async and await

`discord.py` is asynchronous. Network operations take time, so the library uses Python's `asyncio` event loop to handle many tasks without blocking the entire bot.

## A coroutine

An `async def` function creates a coroutine function:

```python
async def say_hello():
    return "Hello"
```

Calling it returns a coroutine object. Use `await` inside another coroutine to run it and receive its result:

```python
message = await channel.send("Hello from the bot!")
```

## Do not block the event loop

Avoid slow synchronous work inside an event or command callback. For example, `time.sleep(10)` blocks the event loop. Use:

```python
import asyncio

await asyncio.sleep(10)
```

For blocking I/O or CPU-heavy work, use an appropriate executor or move the work to a separate process/service.

## `async for` and `async with`

Some discord.py operations are asynchronous iterators or context managers:

```python
async for message in channel.history(limit=20):
    print(message.author, message.content)
```

```python
async with bot:
    await bot.start(TOKEN)
```

## Common async errors

- `RuntimeWarning: coroutine was never awaited`: you called an async function without `await` or scheduling it.
- `asyncio.run() cannot be called from a running event loop`: do not start a second event loop inside a bot callback.
- Blocking calls make the bot lag: replace sleeps and synchronous network work with async alternatives.

!!! tip "Use the library's async methods"
    `await channel.send(...)` is correct. `channel.send(...)` alone only creates a coroutine and does not send the message.

More: [Python asyncio](https://docs.python.org/3/library/asyncio.html).
