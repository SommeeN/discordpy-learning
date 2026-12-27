# Learn discord.py

**Build Discord bots with Python — one practical lesson at a time.**

This guide takes you from your first bot to production-minded projects. Each topic explains what a feature does, shows a focused example, and points to the official reference when you need every parameter and attribute.

<div class="grid cards" markdown>

-   :material-rocket-launch: **New to discord.py?**

    ---

    Start with installation, create your bot application, then run a first bot.

    [:octicons-arrow-right-24: Start learning](getting-started/introduction.md)

-   :material-message-processing: **Want text commands?**

    ---

    Learn prefixes, command arguments, converters, checks, errors and cogs.

    [:octicons-arrow-right-24: Prefix commands](commands/overview.md)

-   :material-slash-forward: **Want slash commands?**

    ---

    Build application commands, buttons, select menus, modals and interactions.

    [:octicons-arrow-right-24: Slash commands](interactions/application-commands.md)

-   :material-server: **Ready to deploy?**

    ---

    Add tasks, logging, secure configuration and a reliable hosting setup.

    [:octicons-arrow-right-24: Advanced guides](advanced/security.md)

</div>

## What is discord.py?

`discord.py` is an asynchronous Python library that communicates with Discord's API. It gives your Python program objects for users, servers, messages, channels, interactions and more. The library also includes optional extensions for prefix commands, recurring tasks and voice support.

## Choose a learning path

| Your goal | Start here |
|---|---|
| Make a bot that responds to messages | [Your First Bot](getting-started/first-bot.md) |
| Understand why a bot cannot read messages | [Gateway Intents](getting-started/intents.md) |
| Make `!hello` commands | [Commands Overview](commands/overview.md) |
| Make `/hello` commands | [Application Commands](interactions/application-commands.md) |
| Add buttons and dropdowns | [Views](interactions/views.md) |
| Split a large bot into files | [Cogs and Extensions](commands/cogs-extensions.md) |
| Run a repeated background job | [Background Tasks](advanced/tasks.md) |

## Version covered

The examples target **discord.py 2.7.x**. Install the latest compatible release with `python -m pip install -U discord.py`. Discord's API and the library can change, so use the [official stable documentation](https://discordpy.readthedocs.io/en/stable/) as the final authority for version-specific details.

!!! warning "Keep your bot token private"
    A bot token is a password. Never paste it into source code that you share, screenshots, public repositories, or chat messages. The [security guide](advanced/security.md) shows a safer environment-variable setup.

## Official resources

- [discord.py documentation](https://discordpy.readthedocs.io/en/stable/)
- [discord.py API reference](https://discordpy.readthedocs.io/en/stable/api.html)
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Discord Developer Documentation](https://discord.com/developers/docs/intro)
