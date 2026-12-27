# Webhooks

A webhook lets an external service or your bot post messages to a channel using a webhook URL or a webhook object. Treat webhook URLs as secrets because possession of the URL can grant permission to post.

## Create a webhook

```python
webhook = await channel.create_webhook(name="Notifications")
```

The bot needs Manage Webhooks permission in that channel.

## Send with a webhook object

```python
await webhook.send(
    content="A service reported an update.",
    username="Notifier",
)
```

## Use a webhook URL

```python
from discord import Webhook

webhook = Webhook.from_url(WEBHOOK_URL, session=session)
await webhook.send("Hello from a webhook")
```

Use an appropriate aiohttp session lifecycle when working with webhook URLs. Do not create a new session for every single send in a long-running process.

## Webhook vs bot message

A webhook is useful for integrations and channel notifications. A normal bot message uses the bot's identity, permissions and authenticated client. Choose the method that matches your use case.

## Security

- Keep webhook URLs out of Git and logs.
- Regenerate or delete a webhook if the URL leaks.
- Validate data from third-party services before posting it.
- Avoid allowing untrusted users to choose arbitrary webhook destinations.

Reference: [Webhook](https://discordpy.readthedocs.io/en/stable/api.html#discord.Webhook).
