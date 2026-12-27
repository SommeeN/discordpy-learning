# Sharding and caching

A normal bot connection is enough for many small and medium bots. Larger bots may need sharding, where guilds are divided across multiple gateway connections.

## What is sharding?

A shard is one gateway connection responsible for a subset of the bot's guilds. Discord can require sharding as an application grows. The bot's application configuration and Discord's current requirements determine the correct setup.

`commands.AutoShardedBot` and `discord.AutoShardedClient` provide automatic sharding support where appropriate. Do not add sharding just because the word sounds faster; it adds deployment and coordination complexity.

## Caches are not databases

The client maintains in-memory caches for objects it has received. Cache availability depends on intents, events, startup state and cache settings. A cache lookup may return `None` even if an object exists remotely.

```python
member = guild.get_member(user_id)  # Cache lookup; may be None
if member is None:
    member = await guild.fetch_member(user_id)  # HTTP request
```

Use `fetch_*` methods when you need fresh data and can afford the API request. Cache frequently accessed data in your own database if the bot needs durable storage.

## Scale-out considerations

- Store shared state outside one process.
- Use a database for durable settings and scheduled jobs.
- Coordinate background jobs to avoid every shard sending duplicates.
- Keep token and shard configuration in environment secrets.
- Monitor reconnects, latency, memory and HTTP errors.

Reference: [AutoShardedBot](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.AutoShardedBot).
