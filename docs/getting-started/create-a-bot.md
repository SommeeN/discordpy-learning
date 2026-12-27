# Create a Discord bot application

A Python library does not create the bot account for you. First create an application and bot user in the Discord Developer Portal.

## Create the application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Sign in and choose **New Application**.
3. Give it a name and create it.
4. Open the **Bot** section and create or configure the bot user if prompted.
5. Use **Reset Token** only when you need a new token, then copy it into a password manager or your local secret store.

## Invite the bot

1. Open **OAuth2 → URL Generator** (or the installation settings available in the portal).
2. Select the scopes required for your bot, usually `bot` and `applications.commands`.
3. Select only the permissions the bot actually needs.
4. Open the generated installation URL and choose a server where you have permission to add apps.

Do not automatically grant Administrator. Granting fewer permissions limits the damage if your bot is misconfigured or compromised.

## Enable privileged intents when needed

Some event categories require privileged intents to be enabled in the Developer Portal and requested in code. The common examples are message content, guild members and presence. Read [Gateway Intents](intents.md) before enabling them.

## Token safety

Your token authorizes the bot. Anyone who obtains it can control the bot within its permissions.

- Never commit it to Git.
- Do not put it in a public issue, screenshot or source snippet.
- Regenerate it immediately if it leaks.
- Prefer an environment variable or a secret manager.

!!! warning "A bot token is not an invite link"
    The token is private credentials. The OAuth2 installation URL is what you share to invite the bot.

Official references: [Discord Developer Portal](https://discord.com/developers/applications) · [OAuth2](https://discord.com/developers/docs/topics/oauth2).
