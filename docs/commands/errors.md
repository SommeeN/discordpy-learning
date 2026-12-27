# Command error handling

Commands can fail because arguments are invalid, checks fail, cooldowns apply, or an API request is rejected.

## Global error handler

```python
@bot.event
async def on_command_error(ctx, error):
    if isinstance(error, commands.CommandNotFound):
        return

    if isinstance(error, commands.MissingRequiredArgument):
        await ctx.send("You are missing a required argument.")
        return

    if isinstance(error, commands.BadArgument):
        await ctx.send("One of the arguments is invalid.")
        return

    if isinstance(error, commands.CommandOnCooldown):
        await ctx.send(f"Try again in {error.retry_after:.1f} seconds.")
        return

    if isinstance(error, commands.MissingPermissions):
        await ctx.send("You do not have permission to use this command.")
        return

    raise error
```

This handler assumes `commands` has been imported from `discord.ext`.

## Local error handler

A command can define its own handler with `@command.error`. Use local handlers for command-specific failures and a global handler for common defaults.

## Handle HTTP errors

```python
try:
    await target_channel.send("Hello")
except discord.Forbidden:
    print("The bot does not have permission to send there.")
except discord.NotFound:
    print("The channel or message no longer exists.")
except discord.HTTPException as error:
    print(f"Discord rejected the request: {error}")
```

Do not silently ignore every exception. Log unexpected failures with a traceback so you can diagnose the cause.

## Do not leak internals

Send a helpful public message, but keep stack traces, tokens and private request details in protected logs.

Reference: [CommandError hierarchy](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#exceptions).
