# Threads and forum channels

Threads are smaller conversations associated with a parent channel or message. Forum channels organise posts into separate threads.

## Create a thread from a message

```python
message = await channel.send("Start a discussion")
thread = await message.create_thread(name="Follow-up discussion")
```

## Send a message in a thread

A thread is messageable, so use the usual send method:

```python
await thread.send("First reply")
```

## Archive and manage threads

Threads can be archived or locked. The bot needs the relevant thread permissions, and Discord controls automatic archive durations and other limits. Check the API reference for the channel type and method you are using.

## Forum channels

A forum channel is designed around posts, with each post represented by a thread. The forum API has different creation options from a normal text channel. Use the official `ForumChannel` reference for the current signature, tags and layout behaviour.

## Permissions and visibility

A thread inherits much of its access from the parent channel, but private threads, membership and thread-specific permissions add additional rules. Do not assume that everyone who can see a parent channel can read every private thread.

References: [Thread](https://discordpy.readthedocs.io/en/stable/api.html#discord.Thread) · [ForumChannel](https://discordpy.readthedocs.io/en/stable/api.html#discord.ForumChannel).
