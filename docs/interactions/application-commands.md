# Application commands (slash commands)

Application commands are registered with Discord and appear in the client's command interface. Slash commands are the most familiar type, but Discord also supports user and message context menu commands.

## Add a slash command

```python
@bot.tree.command(name="ping", description="Check the bot's response")
async def ping(interaction: discord.Interaction):
    await interaction.response.send_message("Pong!")
```

The command is added to the local command tree. Discord does not know about it until you sync the tree.

## Sync global commands

```python
await bot.tree.sync()
```

Sync from a controlled startup or deployment step, not from every command callback. Global command propagation can take time.

## Guild-scoped development commands

```python
TEST_GUILD = discord.Object(id=123456789012345678)

@bot.tree.command(
    name="test",
    description="A command for the test server",
    guild=TEST_GUILD,
)
async def test(interaction: discord.Interaction):
    await interaction.response.send_message("It works!")

# In setup_hook:
await self.tree.sync(guild=TEST_GUILD)
```

Replace the ID with your test server's ID. Guild commands are useful during development. Before release, decide which commands should be global and sync them deliberately.

## Command parameters

Type annotations define supported options:

```python
@bot.tree.command(name="choose")
async def choose(interaction: discord.Interaction, count: int, topic: str):
    await interaction.response.send_message(f"Choosing {count} items about {topic}.")
```

Discord presents typed options to the user. Supported application command parameter types and limits are defined by Discord and discord.py; check the official API reference for the exact current rules.

## Application command registration is separate from permissions

A command can be registered but unavailable in a given context because of its installation contexts, allowed contexts, permissions or server configuration.

References: [Interactions API](https://discordpy.readthedocs.io/en/stable/interactions/api.html) · [Application Commands](https://discord.com/developers/docs/interactions/application-commands).
