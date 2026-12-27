# Your first bot

This example starts a bot, prints when it connects, and adds a simple slash command.

## 1. Install packages

```bash
python -m pip install -U discord.py python-dotenv
```

## 2. Create a `.env` file

```dotenv
DISCORD_TOKEN=put_your_bot_token_here
```

Add `.env` to `.gitignore`. Do not commit it.

## 3. Create `bot.py`

```python
import os

import discord
from discord import app_commands
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv("DISCORD_TOKEN")

if not TOKEN:
    raise RuntimeError("Set DISCORD_TOKEN in your .env file")

intents = discord.Intents.default()

class MyBot(discord.Client):
    def __init__(self) -> None:
        super().__init__(intents=intents)
        self.tree = app_commands.CommandTree(self)

    async def setup_hook(self) -> None:
        # Register global application commands with Discord.
        await self.tree.sync()

    async def on_ready(self) -> None:
        print(f"Logged in as {self.user} (ID: {self.user.id})")

bot = MyBot()

@bot.tree.command(name="hello", description="Say hello to the bot")
async def hello(interaction: discord.Interaction) -> None:
    await interaction.response.send_message(
        f"Hello, {interaction.user.mention}!"
    )

bot.run(TOKEN)
```

## 4. Run it

```bash
python bot.py
```

Invite it with the `bot` and `applications.commands` scopes. After the bot connects and the command sync completes, use `/hello` in a server where the bot is installed.

!!! tip "Global commands can take time to appear"
    During development, use guild-scoped commands to test in one server and sync them to that guild. See [Application Commands](../interactions/application-commands.md).

## What happened?

- `discord.Intents.default()` selects the default gateway intents.
- `discord.Client` manages the connection to Discord.
- `CommandTree` stores application commands.
- `setup_hook` runs during startup before the gateway is fully connected; it is a good place for asynchronous setup.
- `tree.sync()` publishes the local command definitions to Discord.
- `on_ready` runs when the client is ready. It may run again after a reconnect, so avoid putting one-time setup there.
- `bot.run()` starts the event loop and blocks until shutdown.

Next: [understand intents](intents.md), then learn [events](../basics/events.md) and [interactions](../interactions/responses.md).
