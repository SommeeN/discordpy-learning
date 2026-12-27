# Gateway intents

Intents tell Discord which categories of gateway events your application wants to receive. They affect what your bot can see and which event callbacks can run.

## Start with the defaults

```python
intents = discord.Intents.default()
```

Enable only the categories your bot needs. For example, a bot that handles message content with prefix commands usually needs:

```python
intents = discord.Intents.default()
intents.message_content = True
```

A bot that welcomes new members may need:

```python
intents = discord.Intents.default()
intents.members = True
```

## Privileged intents

Message content, guild members and presence are privileged intent categories. Depending on the app and its scale, each may need to be enabled in the Developer Portal and may be subject to Discord approval requirements.

| Intent | Common reason to enable it |
|---|---|
| `message_content` | Read the text, embeds, attachments and components of messages where the intent is required. |
| `members` | Receive member-related events and maintain the member cache. |
| `presences` | Receive member presence and activity updates. |

The exact gateway rules and exemptions are controlled by Discord, not by discord.py. Review the [official privileged intents guide](https://discord.com/developers/docs/events/gateway#privileged-intents).

## Common mistake: portal and code do not match

The intent must be requested in code and enabled in the portal when Discord requires it. Enabling it in only one place is not enough.

## Check intent values

```python
intents = discord.Intents.default()
intents.message_content = True
print(intents.value)
```

!!! warning "Do not enable every intent automatically"
    Requesting data your bot does not need increases privacy exposure and can create approval or policy issues. Use least privilege.

More information: [discord.py Intents API](https://discordpy.readthedocs.io/en/stable/api.html#discord.Intents).
