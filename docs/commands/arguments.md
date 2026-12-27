# Command arguments and converters

The commands extension parses text after a command name and converts it into Python values.

## Basic arguments

```python
@bot.command()
async def add(ctx, first: int, second: int):
    await ctx.send(str(first + second))
```

Calling `!add 5 7` passes `5` and `7` as integers. If conversion fails, the command raises a conversion error that can be handled by an error handler.

## Greedy text

Use `commands.Greedy` when a parameter should consume multiple values of a converter type. Use a keyword-only parameter (`*, text`) when the remaining text should be treated as one string.

```python
@bot.command()
async def say(ctx, *, text: str):
    await ctx.send(text)
```

## Built-in converters

The extension includes converters for common Discord objects, such as users, members, roles, channels and messages. Type annotations can select a converter:

```python
@bot.command()
async def profile(ctx, member: discord.Member):
    await ctx.send(f"Display name: {member.display_name}")
```

If the argument cannot be resolved to an appropriate member, the command fails with a conversion error.

## Optional parameters and defaults

```python
@bot.command()
async def greet(ctx, member: discord.Member = None):
    member = member or ctx.author
    await ctx.send(f"Hello {member.mention}")
```

## Custom converters

For complex parsing, define a converter class or use a `Transform` where supported. Keep parsing deterministic and return a clear error when user input is invalid.

Official reference: [Converters](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#converters).
