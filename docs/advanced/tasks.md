# Background tasks

`discord.ext.tasks` provides helpers for recurring asynchronous work. It handles loop scheduling and common reconnect scenarios more conveniently than writing a manual loop for every use case.

## A simple repeating task

```python
from discord.ext import tasks, commands

class StatusTasks(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        self.status_loop.start()

    def cog_unload(self):
        self.status_loop.cancel()

    @tasks.loop(minutes=5)
    async def status_loop(self):
        print("Five-minute status check")

    @status_loop.before_loop
    async def before_status_loop(self):
        await self.bot.wait_until_ready()
```

## Start tasks at the right time

The gateway connection may not be ready when your program first starts. Use `before_loop` with `wait_until_ready()` when the job depends on a ready client.

## Handle failures

Log exceptions and decide whether a failed operation should retry. Do not let an unhandled task error silently stop important business logic. For database writes, make jobs idempotent so retrying does not duplicate work.

## Avoid tight loops

A loop with no sleep can consume CPU and hit API limits. Use an appropriate interval and respect Discord's rate limits. discord.py handles API rate limits for its own HTTP requests, but it cannot make an abusive design safe.

Reference: [discord.ext.tasks](https://discordpy.readthedocs.io/en/stable/ext/tasks/index.html).
