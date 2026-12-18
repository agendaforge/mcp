# AgendaForge

AgendaForge is event management software for conference and event organizers. The `agendaforge` MCP server reads and manages an organization's events, sessions, agenda, speakers, sponsors, forms and submissions, contacts, registration and email.

- Sign in once with `/mcp auth agendaforge`. It opens the AgendaForge sign-in page in your browser.
- Start with `list_my_orgs` and `list_events` to find the organization and event ids other tools need.
- Read tools run at once. Write and email tools usually file a change for a person on the team to approve in AgendaForge; the result's `status` says whether it ran or is waiting. Tell the user which one happened.
- Use `search` for exact names and `semantic_search` for topics.
- Preview an email with `draft_email` before `send_email`.

Docs: https://agendaforge.app/developers
