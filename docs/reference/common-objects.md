# Common object guide

This page explains how to choose the right object type in everyday code.

## Client and Bot

`discord.Client` provides the connection and gateway event model. `commands.Bot` extends the client with prefix command processing and an application command tree. Choose the higher-level `Bot` when you want the commands extension.

## User and Member

A `User` is a Discord account object. A `Member` includes data associated with one guild, such as roles, nickname and guild permissions. In DMs, there is no guild member context.

## Guild and Channel

A `Guild` is a server. A channel may be a text channel, voice channel, category, thread, forum or another channel type. Check the object's type or supported interface before using type-specific methods.

## Message and Interaction

A `Message` represents a message sent in a channel. An `Interaction` represents an application command or component event. Prefix commands typically receive a `commands.Context`; application commands receive a `discord.Interaction`.

## Cached objects and fetched objects

A `get_*` method generally looks in local cache and can return `None`. A `fetch_*` method generally makes an HTTP request and is awaitable. Fetching can fail and should be handled.

## Snowflake IDs

Discord uses snowflake IDs to identify resources. IDs are stable identifiers; display names are not. Store IDs in a type that can represent the full integer, and do not assume IDs are consecutive.
