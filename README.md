# Wayne for agents

Find buyers, build a list, check replies and track deals in a Wayne workspace. Ask “Onboard me with Wayne” to get started. [Connect your agent](https://www.waynesi.com/agents) and choose Read and Write to save a draft. Keep API keys out of chat.

## Connect

Use the remote MCP server at `https://www.waynesi.com/primitives/v2/mcp`. An existing connection to an older address must be replaced. The workspace owner signs in to Wayne using OAuth. Select only Read for a first test. Never paste passwords or keys into chat.

- In Claude, add a custom connector with this URL and automatic OAuth registration.
- In ChatGPT, open Plugins, select Add, then Add custom MCP server and choose OAuth.
- In Grok, open Connect Apps and add a custom connector.
- For Claude Code, install the plugin and its two skills with the commands below. Open `/mcp` to authenticate.

```sh
claude plugin marketplace add wayne-si/wayne-plugin
claude plugin install wayne@wayne
```

To connect the server alone, choose your client and run its command.

```sh
# Claude Code
claude mcp add --transport http wayne https://www.waynesi.com/primitives/v2/mcp

# Codex
codex mcp add wayne --url https://www.waynesi.com/primitives/v2/mcp
codex mcp login wayne
```

## Plugin packages

Claude Code uses the marketplace entry in this repository. For clients that support Agent Plugins, use the portable directory as the package root. Both include the same two skills. Update and compare both skill copies before releasing.

## What the skills do

- **Run a campaign** helps you find sources, check prices, build and enrich a list, qualify leads and review a draft before sending.
- **Work the pipeline** helps you review incoming replies, follow up, check account health and compare outcomes.

## Contact sources, authority and opt-outs

Wayne processes business contact details on the workspace customer's instructions under the [Wayne Terms](https://www.waynesi.com/terms). Sources include customer imports, authorized Gmail and Outlook connections, public business websites and data providers such as Apollo. Check each record's source before use. A connected account authorizes access to its data. It does not establish that a prospect consented to outreach.

Use only contacts you have a lawful basis to process and permission to contact where required. The customer must establish the basis for each use. Wayne prohibits spam and unsolicited bulk messaging. Do not start outreach when authorization is unclear. Identify the sender, provide a working opt-out and honor requests to stop. In Wayne, use `block_contact` to suppress an address or domain and stop matching active and pending enrollments. Suppression preserves history.

If your details appear in Wayne, email [hey@waynesi.com](mailto:hey@waynesi.com) to object, opt out, request removal or correct your information. Include the affected address and, if known, the sender. See [Privacy](https://www.waynesi.com/privacy).

## Permissions and costs

Read access can expose records, messages and calendars. Write access can change records and spend workspace credits. Sending can contact people or change meetings. Confirm the cost before any paid operation and show the exact audience and messages before sending. Revoke access in [Keys](https://www.waynesi.com/keys).

[Setup and support](https://www.waynesi.com/agents) · [Action catalog](https://www.waynesi.com/primitives/v2/catalog)

## Support

For setup or account help, email [hey@waynesi.com](mailto:hey@waynesi.com). Include your agent name and the step where you got stuck. Keep credentials and customer information out of the email.
