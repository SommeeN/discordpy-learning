# Roles and channels

Guilds contain roles and channels. Managing them requires the relevant bot permissions and respect for Discord's role hierarchy.

## Find a role

```python
role = discord.utils.get(ctx.guild.roles, name="Members")
if role is None:
    await ctx.send("That role does not exist.")
    return
```

This searches the local guild cache. A role name can be changed, so store the role ID in configuration or a database when you need a stable reference.

## Add or remove a role

```python
await member.add_roles(role, reason="Verified by the bot")
await member.remove_roles(role, reason="Verification revoked")
```

The bot needs Manage Roles, and its highest role must be above the role it is trying to manage. Discord's role hierarchy still applies even when the bot has a permission flag.

## Create a text channel

```python
channel = await guild.create_text_channel(
    "bot-logs",
    reason="Create the bot log channel",
)
```

The bot needs Manage Channels. Consider whether the channel should inherit default permissions or use explicit permission overwrites.

## Set a permission overwrite

```python
overwrite = discord.PermissionOverwrite(
    view_channel=True,
    send_messages=False,
)
await channel.set_permissions(member, overwrite=overwrite)
```

An overwrite changes the target member's or role's effective permissions in that channel. Test with a non-admin account, because administrators can bypass many channel restrictions.

## Safe management commands

Before changing roles or channels, validate the target, check the caller's permissions, check the bot's permissions and hierarchy, record an audit reason, and handle `discord.Forbidden` and `discord.HTTPException`.

Reference: [Guild role and channel methods](https://discordpy.readthedocs.io/en/stable/api.html#discord.Guild) · [PermissionOverwrite](https://discordpy.readthedocs.io/en/stable/api.html#discord.PermissionOverwrite).
