# Deploying a bot

A bot must run on a machine or hosting service that can maintain an outbound internet connection. Your local computer is fine for development; a reliable always-on host is better for production.

## Before deploying

- Use a supported Python version.
- Pin or record your dependencies.
- Store the bot token as a host secret or environment variable.
- Confirm required intents are enabled.
- Give the bot only the necessary Discord permissions.
- Add persistent storage for settings or important state.
- Set up logs and a restart policy.

## Generic start command

```bash
python bot.py
```

For a Linux service manager, container, or platform process manager, configure the command and environment variables using the provider's documented method. Do not bake secrets into a Docker image.

## Keep one owner for each task

If you run multiple bot replicas, make sure background jobs are not executed by every replica unless that is intentional. Use a database lock, queue or dedicated worker for jobs that must run once.

## Health checks

Monitor:

- process uptime and restart count;
- gateway connection and reconnect logs;
- heartbeat latency;
- unhandled callback exceptions;
- database and external API availability;
- memory and CPU usage.

## Graceful shutdown

Allow the client to close its connections and clean up database or HTTP sessions. Use `async with bot` or an appropriate lifecycle handler.

## Avoid unstable hosting shortcuts

Free hosting terms, sleep behaviour and network restrictions change frequently. Choose a provider based on its current runtime policy and your bot's availability requirements.
