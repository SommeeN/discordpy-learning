# Buttons and select menus

A `discord.ui.View` groups interactive components such as buttons and select menus. Each component can have a callback.

## Add a button

```python
class ConfirmView(discord.ui.View):
    @discord.ui.button(label="Confirm", style=discord.ButtonStyle.success)
    async def confirm(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_message("Confirmed!", ephemeral=True)
```

Send the view with a message:

```python
await channel.send("Choose an action:", view=ConfirmView())
```

## Add a select menu

```python
class ColourView(discord.ui.View):
    @discord.ui.select(
        placeholder="Choose a colour",
        options=[
            discord.SelectOption(label="Green", value="green"),
            discord.SelectOption(label="Blue", value="blue"),
        ],
    )
    async def select_colour(self, interaction: discord.Interaction, select: discord.ui.Select):
        await interaction.response.send_message(
            f"You chose {select.values[0]}.", ephemeral=True
        )
```

## Restrict who can use a view

Check `interaction.user` in each callback. A view being attached to a message does not automatically mean every user should be able to use it.

## Timeout and persistence

Views can have a timeout. A persistent view needs a `timeout=None`, stable `custom_id` values for its components, and must be registered again when the bot starts (for example, with `bot.add_view(...)`). Persistent views must be designed so callbacks can recover state from the interaction or an external database.

## Acknowledge each component interaction

Every component callback must respond or defer in time. A common pattern is `await interaction.response.send_message(...)` or `await interaction.response.defer()` followed by a followup/edit.

## Newer layout components

The library also provides newer UI Kit components and `LayoutView` APIs. Their supported nesting and response requirements differ from classic views; use the [current Bot UI Kit reference](https://discordpy.readthedocs.io/en/stable/interactions/api.html#bot-ui-kit) when working with those components.

Reference: [View](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.ui.View) · [Button](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.ui.Button).
