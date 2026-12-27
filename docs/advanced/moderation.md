# Moderation actions

Moderation commands can affect real users. Restrict them carefully, record reasons and make sure the bot has the correct permissions.

## Example: delete recent messages

```python
@bot.command()
@commands.guild_only()
@commands.has_permissions(manage_messages=True)
@commands.bot_has_permissions(manage_messages=True, read_message_history=True)
async def clear(ctx, amount: int):
    if not 1 <= amount <= 100:
        await ctx.send("Choose an amount from 1 to 100.")
        return

    deleted = await ctx.channel.purge(limit=amount + 1)
    confirmation = await ctx.send(f"Deleted {len(deleted) - 1} messages.")
    await confirmation.delete(delay=5)
```

This is an educational example. Review channel types, message age and Discord's current bulk-delete restrictions before using it in a real server.

## Kick and ban

Guild moderation methods include operations for kicking and banning members or users. Before using them:

1. Verify that the command is running in a guild.
2. Verify the caller is authorised.
3. Verify the bot has the required permission.
4. Verify the bot's role hierarchy permits the target action.
5. Validate the target and reason.
6. Record an audit reason and handle HTTP errors.

## Timeouts

Timeouts are temporary restrictions on a member. Check the current `Member.timeout` signature and Discord's maximum duration before accepting a requested length. Do not accept arbitrary unvalidated durations.

## Audit logs

Use a clear `reason` for moderation API calls. Audit log access itself requires the relevant permission. Do not log private information beyond what is necessary for moderation accountability.

## Do not build destructive shortcuts

Avoid mass actions based on untrusted input, role-name matching or unverified user IDs. Provide confirmation for high-impact actions and test in a private server.

Reference: [Guild moderation methods](https://discordpy.readthedocs.io/en/stable/api.html#discord.Guild) · [Member](https://discordpy.readthedocs.io/en/stable/api.html#discord.Member).
