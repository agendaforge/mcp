# AgendaForge MCP Servers

Official remote [Model Context Protocol](https://modelcontextprotocol.io) servers for [AgendaForge](https://agendaforge.app), the AI-native event management platform.

Both servers are hosted, remote-only (Streamable HTTP), and published in the [official MCP registry](https://registry.modelcontextprotocol.io) under the `app.agendaforge` namespace. There is nothing to install; paste the URL into any MCP-ready client.

## Main server

```
https://mcp.agendaforge.app/mcp
```

- **Auth:** OAuth 2.1 with dynamic client registration (WorkOS AuthKit). Scoped API keys are also supported for server-to-server use.
- **Registry name:** `app.agendaforge/agendaforge`
- **What it does:** read and manage your events, sessions, speakers, agendas, tracks, rooms, forms, submissions, contacts, and communications. Read tools execute directly. Every write and every outbound communication creates a proposal that a human approves inside AgendaForge before anything changes.
- **Read-only variant:** `https://mcp.agendaforge.app/mcp/readonly` exposes only the read tools.
- Anonymous `initialize` and `tools/list` are supported so agents can inspect the catalog before authenticating. `tools/call` always requires auth.

## Gemini CLI

This repository is also a [Gemini CLI](https://github.com/google-gemini/gemini-cli) extension. Install it, then sign in once:

```
gemini extensions install https://github.com/agendaforge/mcp
```

Inside Gemini CLI, run `/mcp auth agendaforge` to sign in to AgendaForge in your browser. The extension adds the main server above and a short `GEMINI.md` context file.

## Public docs server

```
https://mcp.agendaforge.app/mcp/docs
```

- **Auth:** none.
- **Registry name:** `app.agendaforge/docs`
- **What it does:** `search_docs` and `fetch_doc` over AgendaForge's public documentation and marketing content.

## Discovery surfaces

- Server cards: [`/.well-known/mcp/server-card.json`](https://agendaforge.app/.well-known/mcp/server-card.json), [`/.well-known/mcp/docs-server-card.json`](https://agendaforge.app/.well-known/mcp/docs-server-card.json)
- Auth details: [agendaforge.app/auth.md](https://agendaforge.app/auth.md)
- Developer docs: [agendaforge.app/developers](https://agendaforge.app/developers)
- Agent index: [agendaforge.app/llms.txt](https://agendaforge.app/llms.txt)

## Support

Questions or issues: open an issue here or see [agendaforge.app/contact](https://agendaforge.app/contact).
