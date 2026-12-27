# Practice projects

Use these projects to test what you have learned. Build them in a private test server first.

## 1. Welcome bot

**Skills:** intents, member events, embeds, channels.

Create a welcome message when a member joins. Allow server administrators to configure the destination channel.

## 2. Utility command bot

**Skills:** application commands, arguments, groups, error handling.

Create commands for server information, user information, bot latency and simple calculations.

## 3. Poll bot

**Skills:** messages, reactions or views, permissions, persistent state.

Create a poll with options, count votes, and prevent duplicate votes. Store the poll data so a restart does not erase the results.

## 4. Support ticket panel

**Skills:** buttons, modals, permission overwrites, cogs, database.

Post a persistent button that opens a support channel. Restrict access to the requester and support team. Add a close workflow and audit log.

## 5. Scheduled status bot

**Skills:** `discord.ext.tasks`, HTTP clients, logging, configuration.

Poll a status endpoint on a safe interval and post an update only when the state changes.

## 6. Moderation helper

**Skills:** permissions, checks, audit logging, command errors.

Build a small set of moderation commands. Check both the moderator's authority and the bot's permissions, provide a reason, and log actions in a configured channel.

!!! tip "Build in stages"
    Make the smallest working version first. Then add validation, permissions, persistent storage, tests and logging.
