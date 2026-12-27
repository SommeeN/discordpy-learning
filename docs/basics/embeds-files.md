# Embeds and file attachments

Embeds create rich message layouts with titles, descriptions, fields, thumbnails, images and footers.

## Create an embed

```python
embed = discord.Embed(
    title="Server information",
    description="A short description goes here.",
    color=discord.Color.green(),
)
embed.add_field(name="Members", value="42", inline=True)
embed.add_field(name="Region", value="Worldwide", inline=True)
embed.set_footer(text="Example bot")

await channel.send(embed=embed)
```

## Send a local file

```python
file = discord.File("images/welcome.png", filename="welcome.png")
await channel.send("Welcome!", file=file)
```

To display an attached image inside an embed, use an `attachment://` URL that matches the attachment filename:

```python
embed = discord.Embed(title="Hello")
embed.set_image(url="attachment://welcome.png")
await channel.send(embed=embed, file=discord.File("images/welcome.png"))
```

## Limits and validation

Discord enforces size and content limits for embeds, files and messages. The exact limits can change and may vary by account or server features. Validate user input and consult the [Discord message resource](https://discord.com/developers/docs/resources/message) for current constraints.

## Multiple embeds and files

The `send` method accepts collections of embeds and files within Discord's current limits. Avoid building one enormous embed; split long output into pages or use a view with navigation.

## Do not trust file names

When accepting uploads from users, do not use a submitted filename as a filesystem path. Generate a safe local name, enforce size limits and scan or validate content as appropriate.

Reference: [Embed](https://discordpy.readthedocs.io/en/stable/api.html#discord.Embed) · [File](https://discordpy.readthedocs.io/en/stable/api.html#discord.File).
