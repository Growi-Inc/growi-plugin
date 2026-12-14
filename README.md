# Growi

Growi is where brands run their creator and affiliate programs: campaigns, creators, sales, content and payouts.

This plugin connects your assistant to your Growi organization through Growi's hosted MCP server.

## What you can ask

- Which creators drove the most sales in the last 30 days?
- Show my active campaigns and the applications waiting.
- Why was this creator paid what they were paid last cycle?
- What were my top posts by views this month?

## What it does

- Campaigns: what is live, who is in each one, which applications are waiting.
- Sales and content: who sold what, top posts, videos delivered, views gained.
- Payouts: what each creator is owed and how it was calculated.
- Money: your balance and invoices.
- Your connected Shopify store and TikTok Shop numbers.
- Changes you approve (owners and admins). The assistant shows what will change and asks first.

## Install

- Cursor: add `https://api.growi.io/mcp` as a remote MCP server.
- Gemini CLI: `gemini extensions install https://github.com/Growi-Inc/growi-plugin`
- Antigravity: `agy plugin install https://github.com/Growi-Inc/growi-plugin/tree/main/antigravity`
- Any other assistant: add the same address as a remote MCP server.

## Setup

1. Install the plugin.
2. Click Authorize and sign in to Growi.
3. Pick the organization to connect and click Allow.

There is no API key to copy. You need a Growi organization and a login in it.

The server is `https://api.growi.io/mcp`. It uses OAuth sign-in.

## Access

What the assistant can do follows your role in Growi. A viewer can only read. It sees only the organization you connect. You can remove the connection any time in Growi under Settings, Developer.

## Help

- Docs: https://docs.growi.io/ai/mcp-tools
- Email: support@growi.io
- Privacy: https://www.growi.io/legal/privacy
- Terms: https://www.growi.io/legal/terms
