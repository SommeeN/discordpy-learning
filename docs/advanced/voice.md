# Voice connections and audio

Voice is more involved than sending a text message. You need the voice extra, a bot with permission to connect and speak, and an audio source supported by your environment.

## Install voice dependencies

```bash
python -m pip install -U "discord.py[voice]"
```

For file-based audio playback, install FFmpeg and make sure it is available on your system PATH.

## Connect to a voice channel

Inside a guild command:

```python
@bot.command()
async def join(ctx):
    if ctx.guild is None or ctx.author.voice is None:
        await ctx.send("Join a voice channel first.")
        return

    channel = ctx.author.voice.channel
    await channel.connect()
```

## Play a local audio file

```python
@bot.command()
async def play(ctx):
    voice = ctx.guild.voice_client
    if voice is None:
        await ctx.send("The bot is not connected to voice.")
        return

    source = discord.FFmpegPCMAudio("audio/example.mp3")
    voice.play(source)
```

## Disconnect

```python
if ctx.guild.voice_client is not None:
    await ctx.guild.voice_client.disconnect()
```

## Troubleshooting

- Install the `voice` extra in the same virtual environment as the bot.
- Verify FFmpeg can be run from the terminal.
- Check Connect and Speak permissions in the target channel.
- Confirm the bot is not already connected to a different channel.
- Read the current voice FAQ for platform-specific dependency issues.

Do not download or play audio that you do not have permission to use. Respect copyright and server rules.

References: [Voice API](https://discordpy.readthedocs.io/en/stable/api.html#voice-related) · [discord.py FAQ](https://discordpy.readthedocs.io/en/stable/faq.html).
