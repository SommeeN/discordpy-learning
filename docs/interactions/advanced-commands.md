# Autocomplete, groups and context menus

Application commands can be organised and made easier to use with autocomplete, groups, subcommands and context menus.

## Autocomplete

```python
from discord import app_commands

@bot.tree.command(name="language")
@app_commands.describe(name="Choose a language")
async def language(interaction: discord.Interaction, name: str):
    await interaction.response.send_message(f"Selected: {name}")

@language.autocomplete("name")
async def language_autocomplete(
    interaction: discord.Interaction,
    current: str,
):
    choices = ["Python", "JavaScript", "Rust", "C#"]
    return [
        app_commands.Choice(name=item, value=item)
        for item in choices
        if current.lower() in item.lower()
    ][:25]
```

Autocomplete callbacks return a bounded list of choices. Keep them fast; they are part of an interactive UI flow.

## Groups and subcommands

```python
class Utility(app_commands.Group):
    @app_commands.command(name="add", description="Add two numbers")
    async def add(self, interaction: discord.Interaction, a: int, b: int):
        await interaction.response.send_message(str(a + b))

bot.tree.add_command(Utility(name="utility", description="Utility commands"))
```

This creates a grouped command such as `/utility add`.

## User and message context menus

Context menu commands appear when a user right-clicks a user or message in Discord.

```python
@app_commands.context_menu(name="Show user ID")
async def show_user_id(interaction: discord.Interaction, user: discord.User):
    await interaction.response.send_message(str(user.id), ephemeral=True)

bot.tree.add_command(show_user_id)
```

Message context menus use `discord.Message` as the target parameter.

## Transformers and range validation

For more structured command input, the application command API includes choices, ranges, transformers and locale support. These features have specific supported types and limits; consult the official interactions reference before designing a complex command signature.

Reference: [Application command decorators](https://discordpy.readthedocs.io/en/stable/interactions/api.html#decorators) · [Transformers](https://discordpy.readthedocs.io/en/stable/interactions/api.html#transformers).
