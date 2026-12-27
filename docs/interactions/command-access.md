# Application command access and permissions

Application commands have both Discord-side availability settings and runtime checks in your callback. Use both appropriately.

## Require a permission

```python
from discord import app_commands

@bot.tree.command(name="slowmode")
@app_commands.checks.has_permissions(manage_channels=True)
async def slowmode(interaction: discord.Interaction):
    await interaction.response.send_message("You can manage channels.", ephemeral=True)
```

The check evaluates the invoking user's permissions. It does not automatically check the bot's permissions for the operation you perform afterward.

## Restrict to guild context

```python
@bot.tree.command(name="server_info")
@app_commands.guild_only()
async def server_info(interaction: discord.Interaction):
    await interaction.response.send_message(interaction.guild.name)
```

## Default permissions and command contexts

The application command API includes decorators and settings for default permissions, allowed installation types and allowed contexts. These control where commands can be installed and used. Their availability depends on command type and Discord's current application command rules.

## Handle check failures

Use a command-specific error handler or the command tree's error handler to turn a failed check into a useful response. Do not expose traceback details to the user.

## Never rely on the UI alone

A command being hidden from a user is not a replacement for validating every sensitive operation. Check permission, ownership, role hierarchy and target scope inside the application logic too.

Reference: [Application command checks](https://discordpy.readthedocs.io/en/stable/interactions/api.html#checks) · [Allowed contexts](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.app_commands.allowed_contexts).
