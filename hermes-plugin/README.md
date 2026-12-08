# Waitlister for Hermes

Create product-launch waitlists, publish hosted landing pages and manage signups from Hermes.
The plugin runs the official Waitlister MCP server, [`@waitlister/mcp`](https://www.npmjs.com/package/@waitlister/mcp),
and adds two skills: one that sets it up and one that launches a waitlist.

## What you can ask for

- "Is my Waitlister key working, and can I create another waitlist?"
- "Create a waitlist for my new product"
- "Launch my waitlist with a landing page, dark theme, and publish it"
- "Generate a landing page: bold, dev-tool look" (AI builder, 1 credit)
- "How many subscribers do I have?"
- "Tag everyone with 3+ referrals as beta, then list who's tagged beta" (Growth plan or higher)

## Install

```bash
hermes plugins install waitlister
hermes plugins enable waitlister
```

## Set up

You need Node.js 18 or later with `npx` on your PATH, and a [Waitlister](https://waitlister.me)
account. The free plan works.

1. In Waitlister, verify your email, then go to **Settings → API keys** and create an account
   key (`wl_acct_…`).
2. Save the key in Hermes:
   - Hermes Desktop: open **Settings → Plugins → Waitlister**, paste it into **Waitlister
     account key** and save.
   - Terminal: run `hermes plugins config waitlister`.
3. Start a new session, or run `/reload mcp`, and ask "Is my Waitlister key working?"

If something doesn't connect, ask Hermes to set up Waitlister. The `waitlister-setup` skill
checks each step in order.

## Approvals

The server is declared `trust: untrusted`. Hermes asks before a Waitlister tool that can
change your account runs (once, for the session, or always, per tool) and names the cost of
`generate_landing_page`, one AI credit per call. In unattended runs, such as cron, those
tools are refused. To lift that, add a same-name `waitlister` entry under `mcp_servers` in
`config.yaml`.

## Tools

The server has 17 tools. Creating waitlists, building and publishing landing pages
(including AI-generated ones), adding signups and reading stats work on every plan. Reading,
updating, deleting and tagging subscribers need the Growth plan or higher. The full list is in
the [main README](https://github.com/ilpr/waitlister-mcp#tools).

## What this plugin does on your machine and network

- **Local process.** Hermes starts the server with `npx -y @waitlister/mcp@1.5.0`. npm
  downloads that exact version on first start. The server runs only while Hermes runs it,
  and has no database, telemetry or analytics. The package itself holds no code: two JSON
  files, two skills and an image.
- **Network.** The server sends only the API requests you ask for, over HTTPS, to the
  Waitlister API at `https://waitlister.me/api/v1`, authenticated with your key. A request
  includes the arguments passed to the tool, such as a waitlist name, landing-page copy, or
  the email address of a subscriber you add. Nothing is sent anywhere else.
- **Credentials.** Hermes stores the key in your profile's `.env` as
  `WAITLISTER_ACCOUNT_KEY` and hands it to the server when it starts. The server gets no
  other variable from your profile. The key is not stored in this package.
- **Your Waitlister account.** Tools create waitlists, publish and unpublish landing pages
  (a published page is public), and add, update and delete subscribers. A deleted subscriber
  can't be restored. `generate_landing_page` spends one AI credit per call.
- **Identification headers.** Requests carry the server's name and version
  (`waitlister-mcp/1.5.0`), the SDK version, the Node version, and the name and version
  Hermes announces when it connects, so Waitlister can tell agent traffic from other API
  traffic. These headers carry no prompt text, file paths, or machine or user identifiers.

## Version pinning

`mcp.json` pins `@waitlister/mcp@1.5.0`. A newer version reaches Hermes users through a
commit here followed by a reviewed pin bump in the Hermes plugin catalog.

## Privacy

Full policy: https://waitlister.me/privacy-policy

Data that reaches the Waitlister API is handled under the Waitlister privacy policy, the
same terms as the web dashboard. Waitlist and subscriber records stay in your account until
you delete them. Waitlister does not sell your data. Designs requested through
`generate_landing_page` are made by Waitlister's AI page builder, which sends your design
prompt to a third-party model provider. The privacy policy lists the current subprocessors.

You can revoke the key at any time under **Settings → API keys**, which immediately stops the
server from reaching your account. To take the key off your machine, clear **Waitlister
account key** in the plugin's settings, or delete `WAITLISTER_ACCOUNT_KEY` from your
profile's `.env`.

## Support

Contact Waitlister at https://waitlister.me/contact.

## License

MIT. See [LICENSE](https://github.com/ilpr/waitlister-mcp/blob/main/LICENSE).
