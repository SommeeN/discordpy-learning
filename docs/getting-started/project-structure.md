# Organising a bot project

A single Python file is fine for a tiny bot. As features grow, split the code into modules and use cogs to keep commands and listeners together.

## Example layout

```text
my-bot/
├── .env                 # Local secrets; never commit
├── .gitignore
├── bot.py               # Creates and starts the bot
├── requirements.txt
└── cogs/
    ├── __init__.py
    ├── greetings.py
    └── moderation.py
```

## Keep startup code small

`bot.py` should usually handle configuration, intents, bot creation, extension loading and startup. Put related features in cogs.

## A useful `.gitignore`

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
```

## Keep configuration separate

Read tokens and environment-specific settings from environment variables. Keep normal configuration, such as a default prefix or feature toggle, separate from secrets.

## Avoid circular imports

A common design is to pass the bot instance into extensions via `setup(bot)` rather than importing the global bot object from `bot.py` in every cog.

Next: [Cogs and Extensions](../commands/cogs-extensions.md).
