---
name: waitlister-setup
description: Set up the Waitlister plugin after installing it. Use when Waitlister tools are missing, a Waitlister tool fails with an authentication error, WAITLISTER_ACCOUNT_KEY is missing, or the user asks how to set up Waitlister in Hermes.
---

# Set up the Waitlister plugin

The Waitlister MCP server runs on the user's machine through `npx` and reads one secret,
`WAITLISTER_ACCOUNT_KEY`, which Hermes passes to it from the profile's `.env`. Two things
must be in place before its tools appear:

1. Node.js 18 or later, with `npx` on the PATH.
2. `WAITLISTER_ACCOUNT_KEY` saved in Hermes.

If either one is missing, the server fails the same way: no Waitlister tools. Work through
the steps in order instead of guessing which one it is.

## 1. Check Node.js

Run `node --version`. It must print v18 or later.

If the command fails or the version is older, tell the user to install the current LTS
from https://nodejs.org, then restart Hermes. Ask before running any install command
yourself.

## 2. Get an account key

1. Create a free account at https://waitlister.me and verify the email address. Waitlister
   won't create a key for an unverified account.
2. Go to **Settings → API keys** and create an **account API key**. It starts with
   `wl_acct_`.

Account keys work on every plan, including free, and can create waitlists on their own.
The user doesn't need the dashboard to get started.

Never ask the user to paste the key into the chat. If they paste it anyway, tell them to
revoke it under **Settings → API keys** and create a new one.

## 3. Save the key in Hermes

The user saves the key themselves, in one of two places:

- **Hermes Desktop:** open **Settings → Plugins → Waitlister**, paste the key into
  **Waitlister account key** and save.
- **Terminal:** run `hermes plugins config waitlister` and enter the key at the masked
  prompt.

Both store the key in the profile's `.env` as `WAITLISTER_ACCOUNT_KEY`. Hermes restarts the
Waitlister server with the new key. If the tools still don't appear, tell the user to start
a new session or run `/reload mcp`.

## 4. Confirm the connection

Call `get_account`. It is read-only and answers three things in one call: whether the key
works, the plan, and `waitlists.can_create` (whether the next `create_waitlist` would
succeed).

Hermes asks the user to approve a Waitlister tool before it runs when the tool can change
something. That prompt is expected.

- **The call fails with an authentication error:** the key is wrong or revoked. Have the
  user check that they saved the full `wl_acct_…` key. If they did, they create a new key
  and repeat step 3.
- **No Waitlister tools are available at all:** the server didn't start. It exits at
  startup when the key is missing, so go back through steps 1 to 3.

When `get_account` succeeds, report the plan and whether the user can create a waitlist,
then continue with what they asked for.
