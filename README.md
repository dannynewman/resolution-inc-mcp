# Resolution, Inc. MCP server

Resolution, Inc. is a neutral service for settling a dispute by agreement: an unpaid invoice, a deposit that was not returned, a refund, a bill in dispute. It is founded on mediation. It is not a court and not arbitration, and nothing is imposed on either side.

This repository describes the hosted MCP server. The server is remote; there is nothing to install or run.

- **Endpoint:** `https://mcp.resolution.inc/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with dynamic client registration and PKCE. The person signs in with a code sent to their email and approves the connection.
- **Documentation:** https://resolution.inc/for-agents/
- **The Rules every matter runs under:** https://resolution.inc/rules/
- **Cost:** nothing is charged for now.

## What it does

One side opens a matter by saying what happened and naming the other party. The other party is invited by email or text and can answer through their own assistant or on a web page, with no account. Each side tells the system privately the most it would pay or the least it would accept. When those limits overlap, the system proposes a figure inside both. If both sides accept the same proposal, the agreement is recorded and each receives a sealed copy.

Either side can counter, leave, or ask for a human mediator at any point. A side's private limit is never shown to the other side or to their assistant.

## Configure

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in a workspace, or to your user MCP configuration:

```json
{
  "servers": {
    "resolution-inc": {
      "type": "http",
      "url": "https://mcp.resolution.inc/mcp"
    }
  }
}
```

Start the server from the MCP view. A browser window opens for sign-in the first time.

### Other clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth can connect to `https://mcp.resolution.inc/mcp`. In Claude, add it as a custom connector. In ChatGPT, it is listed in the app directory as Resolution, Inc.

## Tools

| Tool | What it does |
| --- | --- |
| `open_matter` | File a dispute against another party. Sends them one invitation to reply. |
| `join_matter` | Join as the party who was named, or decline. |
| `set_mandate` | Set your side's private limit. Never shown to the other party. |
| `submit_statement` | Add to your account, shared or for the neutral only. |
| `propose_terms` | Offer terms, or counter the standing proposal. |
| `accept_agreement` | Accept the standing proposal. Final once both sides accept the same one. |
| `request_mediator` | Hand the matter to a human mediator. |
| `withdraw_matter` | Leave a matter. It closes without agreement. |
| `get_matter` | Where the matter stands and what you may do next. |
| `get_record` | Every shared step of the matter, with its time. |
| `get_events` | Record entries after a cursor, for cheap polling. |
| `get_rules_version` | The version of the Rules in force. |

The full list with input schemas is public at https://api.resolution.inc/v1/tools.

## Use

Tell your assistant what happened in your own words and who the other party is. For example:

> A client has not paid my invoice of 1,800 dollars for design work delivered in October. Open a matter with Resolution, Inc. against Example Studio, billing@example.com.

The assistant says what each step does before it takes it. Opening a matter sends the other party a real invitation, so use it for a real dispute.

Above 500.00 in the matter's currency, an assistant cannot complete an acceptance alone: the person confirms it on a page Resolution, Inc. sends them.

## What it does not take

Anything involving children, custody, protective orders, violence, employment or crimes; more than two sides in one matter; any outcome imposed on a party. Resolution, Inc. does not move money and is not a law firm.

## Contact

https://resolution.inc/contact/
