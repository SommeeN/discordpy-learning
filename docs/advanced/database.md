# Databases and persistent data

A Discord bot's Python variables disappear when the process restarts. Use a database or another durable store for settings, polls, tickets, reminders and user preferences.

## Store IDs, not names

Use stable Discord snowflake IDs as keys. Usernames, nicknames, channel names and role names can change.

## Use asynchronous database access

Because discord.py callbacks run on an asyncio event loop, an async database driver is usually a good fit. A synchronous database call can block every other coroutine while it waits.

## Parameterise queries

Never build SQL by inserting raw user input into a query string. Use placeholders supported by your database driver:

```python
# Pseudocode: placeholder syntax varies by database library.
await database.execute(
    "INSERT INTO settings (guild_id, prefix) VALUES (?, ?)",
    (guild_id, prefix),
)
```

The `?` placeholder shown here is illustrative; use the exact parameter style of the driver you choose.

## Design for multiple processes

If you run multiple shards or replicas, do not store shared settings only in local memory. Use a shared database, queue or cache. Use transactions and unique constraints to avoid duplicate records.

## Keep credentials separate

Database passwords belong in environment variables or a secret manager. Use a separate database account with only the permissions the bot needs.

## Make jobs safe to retry

A scheduled task may run again after a restart or network failure. Make job operations idempotent where possible, and record completion state in durable storage.
