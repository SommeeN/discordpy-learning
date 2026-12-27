# Testing a Discord bot

Testing helps catch bugs before they reach a server. Separate the code that makes decisions from the code that sends Discord requests.

## Test normal Python logic first

If a function calculates a price, chooses a response or validates configuration, it should not need a live Discord connection. Test that function directly with ordinary inputs and outputs.

## Use a test server

For gateway events, permissions, slash command registration and UI interactions, use a private test server and a dedicated test application. Do not experiment with destructive moderation commands in a real community.

## Mock external dependencies

Database calls, HTTP services and time-dependent functions can be mocked or replaced with test doubles. This makes tests repeatable and avoids contacting Discord or third-party services unnecessarily.

## Test failure cases

Test at least:

- missing or malformed configuration;
- missing permissions and role hierarchy;
- unavailable channels or members;
- invalid user input;
- interaction acknowledgement and timeout paths;
- database outages and duplicate task execution.

## Do not publish test credentials

Use a separate test bot token stored in a local secret or CI secret. Never include tokens in fixture data, test snapshots or logs.
