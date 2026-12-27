# Interaction responses

An interaction is created when a user invokes an application command or uses a component. Discord expects an initial acknowledgement within a short deadline. An interaction response can only be sent once.

## Respond once

```python
@bot.tree.command(name="hello")
async def hello(interaction: discord.Interaction):
    await interaction.response.send_message("Hello!")
```

## Send a private response

```python
await interaction.response.send_message(
    "Only you can see this response.",
    ephemeral=True,
)
```

The exact visibility options are part of Discord's interaction response API; consult the current library reference for changes to message flags.

## Defer long work

When the command needs time to query a database or external service, acknowledge first:

```python
await interaction.response.defer(thinking=True)

result = await slow_database_query()
await interaction.followup.send(f"Finished: {result}")
```

A deferred response is still the initial response. After deferring, send the result with `interaction.followup` or edit the original response as appropriate.

## Edit the original response

```python
await interaction.edit_original_response(content="Updated result")
```

## Common response mistake

Calling `interaction.response.send_message()` twice raises an interaction response error. For additional messages, use a followup. For a long-running callback, defer before the acknowledgement deadline.

## Interaction tokens expire

Do not store an interaction token as a permanent credential. Follow Discord's lifetime rules for interaction responses and followups.

Reference: [Interaction](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.Interaction) · [InteractionResponse](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse).
