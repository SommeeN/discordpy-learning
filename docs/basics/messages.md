# Messages and channels

Discord messages belong to channels. A `discord.Message` represents a message; a `discord.abc.Messageable` object represents something that can send messages.

## Send a message

```python
await channel.send("Hello, Discord!")
```

Inside a prefix command, use the context:

```python
@bot.command()
async def hello(ctx):
    await ctx.send(f"Hello, {ctx.author.mention}!")
```

Inside an application command, respond through the interaction:

```python
@bot.tree.command(name="hello")
async def hello(interaction: discord.Interaction):
    await interaction.response.send_message("Hello!")
```

The response mechanism depends on the context. Do not use `ctx.send` in a callback that only receives an `Interaction`.

## Read a message

```python
message = await channel.fetch_message(123456789012345678)
print(message.author, message.content)
```

Fetching makes an HTTP request. `channel.get_partial_message(message_id)` creates a partial message reference without fetching all message data.

## Edit and delete

```python
await message.edit(content="Updated text")
await message.delete()
```

The bot needs appropriate permissions, and Discord may reject operations on messages it cannot manage.

## Message history

```python
async for message in channel.history(limit=25):
    print(message.created_at, message.author, message.content)
```

Message history requires the relevant channel permissions. Reading message content is also affected by intents and Discord's rules.

## Mentions

Use `member.mention` or `user.mention` instead of manually formatting mention IDs. For user-provided content, control mention parsing where appropriate to prevent accidental mass mentions.

```python
allowed = discord.AllowedMentions.none()
await channel.send(untrusted_text, allowed_mentions=allowed)
```

Reference: [Message](https://discordpy.readthedocs.io/en/stable/api.html#discord.Message) · [TextChannel](https://discordpy.readthedocs.io/en/stable/api.html#discord.TextChannel).
