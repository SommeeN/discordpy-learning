# Modals and text inputs

A modal is a form-like interface opened in response to an interaction. Use it when a user needs to submit structured text or a small set of fields.

## Define a modal

```python
class FeedbackModal(discord.ui.Modal, title="Send feedback"):
    subject = discord.ui.TextInput(
        label="Subject",
        placeholder="What is this about?",
        max_length=80,
    )
    details = discord.ui.TextInput(
        label="Details",
        style=discord.TextStyle.paragraph,
        max_length=1000,
    )

    async def on_submit(self, interaction: discord.Interaction):
        await interaction.response.send_message(
            f"Thanks! Your subject was: {self.subject}",
            ephemeral=True,
        )
```

## Open the modal

A modal must be sent as the initial response to an interaction, such as a button press or slash command:

```python
@bot.tree.command(name="feedback")
async def feedback(interaction: discord.Interaction):
    await interaction.response.send_modal(FeedbackModal())
```

## Validate input

A text input's length constraints are helpful, but your application should still validate the submitted value. Escape user-provided text when placing it in formatted output, and never treat it as SQL, a filesystem path or trusted HTML.

## One initial response

You cannot defer an interaction and then open a modal as a second initial response. Plan the flow so `send_modal` is the acknowledgement for the interaction that opens it.

Reference: [Modal](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.ui.Modal) · [TextInput](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.ui.TextInput).
