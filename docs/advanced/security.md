# Configuration and security

A reliable bot keeps secrets out of source code, requests the minimum required permissions, and validates untrusted input.

## Use environment variables

Install `python-dotenv` for local development:

```bash
python -m pip install python-dotenv
```

Create a local `.env` file:

```dotenv
DISCORD_TOKEN=replace_with_your_token
```

Load it:

```python
import os
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv("DISCORD_TOKEN")
if not TOKEN:
    raise RuntimeError("DISCORD_TOKEN is not configured")
```

On hosted services, configure the secret in the provider's environment settings instead of uploading a `.env` file.

## Protect the token

- Put `.env` in `.gitignore`.
- Never hard-code a real token in examples.
- Regenerate the token if it appears in a public repository or screenshot.
- Do not print authorization headers, tokens or interaction credentials in logs.

## Request the minimum permissions

Grant only the permissions required by your features. Use application command permissions, checks and runtime authorization where appropriate. Do not assume that hiding a command in the UI secures its callback.

## Validate inputs

Treat message text, modal fields, attachments, filenames, URLs, webhook payloads and database values as untrusted. Validate lengths and formats, use parameterized SQL, restrict file paths, and avoid executing user-provided code.

## Avoid mention abuse

When echoing user-supplied text, consider `discord.AllowedMentions.none()` to stop unintended user, role or everyone mentions.

## Rate limits and privacy

Use library methods rather than repeatedly hand-calling endpoints. Store only the data your bot needs, explain data collection to server administrators, and follow Discord's Developer Terms and policies.

References: [Discord Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy) · [OAuth2](https://discord.com/developers/docs/topics/oauth2).
