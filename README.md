<img src="logo.png" width="72" alt="USProxy logo">

# USProxy MCP server

Tell Claude, ChatGPT or your code editor which proxies you need, and the lines come back in the chat. They are written from the plans on your own [USProxy](https://usproxy.io) account.

The server is hosted at usproxy.io. There is nothing to download: every app gets the same address.

```text
https://usproxy.io/api/mcp
```

An account is all it takes, and [the plan you get for linking Discord](https://usproxy.io/docs/account/free-trial) works too.

## Set it up

### Apps with a command line

Add the server with one command, then sign in to USProxy from the app.

| App | Add the server | Sign in |
|---|---|---|
| Claude Code | `claude mcp add --transport http usproxy https://usproxy.io/api/mcp` | type `/mcp` and pick usproxy |
| Codex | `codex mcp add usproxy --url https://usproxy.io/api/mcp` | run `codex mcp login usproxy` |
| Gemini CLI | `gemini mcp add --transport http usproxy https://usproxy.io/api/mcp` | type `/mcp auth usproxy` |

Gemini CLI can also install this repository as an extension, which adds the same address:

```bash
gemini extensions install https://github.com/USProxy/usproxy-mcp
```

### Claude

[Connectors](https://claude.ai/customize/connectors) > **Add** > **Add custom connector**. Paste the address, press **Add** once more and then **Connect**. Claude's Free plan has room for one custom connector.

### ChatGPT

[Plugins](https://chatgpt.com/plugins), in a browser > the plus > **Add custom MCP server**. Call it USProxy, paste the address, set the sign-in to **OAuth**, accept the warning and press **Create as a plugin**. Install it and it is ready: type `@` in a chat and pick USProxy. On a company account an admin may have to allow it.

### VS Code

Command Palette > **MCP: Add Server** > **HTTP**. Paste the address and name it `usproxy`.

### Grok Build, formerly Cursor

Copy [`examples/mcp.json`](examples/mcp.json) into `~/.cursor/mcp.json`, then open **Customize** and sign in next to usproxy.

### Anything else

An app that takes a remote MCP server (Streamable HTTP) needs the address and nothing more, if it can open a sign-in page. If it can't, use a key.

## Keys, for machines without a browser

Make one in the USProxy dashboard under **Settings** > **AI assistants** > **Keys**. You see it once, so copy it then. It goes in a header:

```bash
claude mcp add --transport http usproxy https://usproxy.io/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

[`examples/mcp-with-key.json`](examples/mcp-with-key.json) has the same thing for apps that read a file. Five keys fit on an account, and deleting one cuts it off at once.

## Try these

- "Give me 20 proxies in Texas that keep their IP for an hour."
- "One proxy in Chicago as a SOCKS5 URL."
- "Which internet providers can I pick in Germany?"
- "How many gigabytes are left on my residential plan, and when do they run out?"
- "Test the first line and write me the Python for it."

A line looks like this. The place and the session are words in the username:

```text
geo.gw.usproxy.io:8080:USERNAME-country-us-state-texas:PASSWORD
```

## The eight tools

| Tool | Gives back |
|---|---|
| `get_account` | Username, email, balance and the number of running plans |
| `list_plans` | Every plan: product, state, last day, gigabytes used and left |
| `get_plan` | Host, ports, proxy username and password of one plan |
| `get_usage` | Traffic from the last hour up to all time, and the day the plan runs out at its current pace |
| `list_locations` | The countries a plan reaches, with the states, cities, internet providers or carriers in each |
| `make_proxies` | Up to 500 lines, rotating or sticky, HTTP or SOCKS5, in the format you ask for |
| `test_proxy` | The IP a line leaves from, where it is and how long it took |
| `write_code` | A short program for the line in cURL, Python or Node.js |

What can be targeted depends on the plan: [location targeting](https://usproxy.io/docs/location-targeting) has the list.

## What it can't do

It has no tool that buys, renews, tops up or changes a plan. The only thing it uses is the few KB of traffic a proxy test takes.

It does see the proxy logins of your plans, because the lines are made of them. So:

- Before you press **Allow**, check the address the app goes back to. An app picks its own name, so the name proves nothing.
- **Settings** > **AI assistants** lists every app you let in. **Disconnect** stops one from its next request on.
- Don't commit a file that has your key in it.

## About USProxy

USProxy (usproxy.io) sells residential, mobile, ISP, datacenter and IPv6 proxies with IPs in 200+ countries. You pay by the gigabyte, by the day or by the IP, from a balance topped up in crypto. There is no subscription.

- Website: https://usproxy.io
- Documentation: https://usproxy.io/docs
- This server, in detail: https://usproxy.io/docs/account/ai-assistants
- Prices: https://usproxy.io/pricing
- Uptime: https://usproxy.io/status
- Terms and refunds: https://usproxy.io/terms
- Privacy: https://usproxy.io/privacy
- Help: support@usproxy.io, or the live chat on the website

## License

[MIT](LICENSE) for the files in this repository. The server's own code is not published.
