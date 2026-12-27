# Hybrid commands

A hybrid command can be invoked as a prefix command and exposed as an application command. This is useful when you want a single callback to support both invocation styles.

```python
from discord.ext import commands

@bot.hybrid_command(name="echo", description="Repeat a message")
async def echo(ctx: commands.Context, *, text: str):
    await ctx.send(text)
```

The command can be called with the configured prefix (for example, `!echo hello`) and, after syncing, as `/echo`.

## Hybrid command rules

- The callback receives a `commands.Context` in both modes.
- Application command parameters have additional type and description constraints.
- Not every prefix-command feature maps directly to an application command.
- Application commands must be synced to Discord.

## Sync after registration

```python
async def setup_hook(self):
    await self.tree.sync()
```

For development, use guild-scoped sync so changes appear quickly in one test server. Do not repeatedly sync on every interaction.

## When to use hybrid commands

Use them when both command styles are genuinely helpful. If a feature is designed around interactions, buttons, modals and structured options, a dedicated application command may be clearer.

Reference: [Hybrid Commands](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#hybrid-commands).
