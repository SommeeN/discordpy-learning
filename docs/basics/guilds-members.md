# Servers, members and users

Discord calls a server a **guild** in its API. A `discord.Guild` is the server object. A `discord.Member` is a user as they appear inside one guild, while `discord.User` represents the account without guild-specific information.

## Get the guild from a message

```python
@bot.command()
async def server(ctx):
    if ctx.guild is None:
        await ctx.send("This command must be used in a server.")
        return

    await ctx.send(f"You are in {ctx.guild.name}.")
```

## Member vs User

A member has guild-specific data such as roles, nickname and guild permissions. A user has global account information such as username and ID.

```python
member = ctx.author  # Usually a discord.Member in a guild command
print(member.display_name)
print(member.roles)
```

In a direct message, `ctx.guild` is `None` and the author may be a `discord.User`.

## Cache lookup vs API fetch

`guild.get_member(user_id)` checks the local cache and may return `None`. `await guild.fetch_member(user_id)` requests the member from Discord and can fail due to permissions or missing data.

Similarly, use `bot.get_user(user_id)` for cache lookup and `await bot.fetch_user(user_id)` for an API fetch.

## Guild availability

`bot.guilds` contains guilds currently available to the client. A bot may not have all members cached. Do not assume that iterating a cache is a complete database of the server.

## IDs

Discord IDs are snowflakes. Store them as integers or strings in your database. Do not hard-code a name as a unique identifier: names and nicknames can change.

Reference: [Guild](https://discordpy.readthedocs.io/en/stable/api.html#discord.Guild) · [Member](https://discordpy.readthedocs.io/en/stable/api.html#discord.Member) · [User](https://discordpy.readthedocs.io/en/stable/api.html#discord.User).
