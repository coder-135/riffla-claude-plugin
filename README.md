# Riffla for Claude

Riffla is an outreach workspace for sales and recruiting teams. This plugin connects Claude to your Riffla account and teaches it how to prospect, check contact history, write in your voice and run sequences the way Riffla intends.

## What it does

- **Find people** in Riffla's global professional database and save them as leads.
- **Check before you contact**: the Contact Guard tells Claude whether a teammate already reached someone, whether they said no, or whether they are in another sequence.
- **Answer from your Company Brain**: what you sell, who you sell to, how you handle objections, in your own words.
- **Draft LinkedIn and email messages in your voice**, saved to Riffla for review. Claude never sends a message to a person; a sequence you launch is sent by Riffla.
- **Write and schedule LinkedIn posts**: Claude writes a post from your Company Brain in your voice and shows it to you. Only after your clear OK does Riffla publish it, on your profile or a company page, at the time you choose. Claude can also read what a post did and save the people who reacted as leads.
- **Run sequences**: add leads to a sequence you designed in Riffla, read replies, record outcomes and see what works.
- **Signals**: see which watched companies are worth contacting now, and why, with the quote that proves it.

## Install

In Claude Code:

```
/plugin marketplace add coder-135/riffla-claude-plugin
/plugin install riffla@riffla
```

In Claude on the web or desktop, you can also add Riffla by hand as a custom connector with the URL `https://api.riffla.com/api/v1/mcp` (Customize, Connectors, Add custom connector), then sign in and press **Allow**.

## Use it

Open the plugin's **Connectors** tab and connect Riffla: you sign in to your Riffla account and press **Allow**. Then ask Claude things like:

- "Find 10 SAP FICO consultants in Munich and check whether anyone on my team has contacted them."
- "What do we say when a candidate asks about salary? Answer from our Company Brain."
- "Draft a short LinkedIn message to my newest lead in my own voice."

Full setup guide: https://riffla.com/connect/claude

## Data

The plugin contains no code and runs nothing on your computer. Its only connector is Riffla's own MCP server at `https://api.riffla.com/api/v1/mcp`, which acts as the member who signed in, with exactly that member's access. Claude receives the leads, Company Brain text, drafts and replies your account can see, on your request, and nothing else; Riffla stores what Claude saves (leads, knowledge, drafts, enrolments, posts) in your workspace the same way the dashboard does. Searching the professional database and revealing contact details use your workspace's Riffla credits, and the tools say so before spending. Privacy policy: https://riffla.com/privacy. Disconnect at any time from Claude or from Riffla under Settings, Connected assistants.

## Support

support@riffla.com or https://riffla.com/support
