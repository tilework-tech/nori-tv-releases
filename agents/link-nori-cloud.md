# Link a TV to Nori cloud

This lets the user's agents in Nori Sessions send to the TV. An agent in a private Nori Sessions web chat does the pairing. You hand the user over to it.

## Send this

Make sure that the TV shows **Pair with this TV**. Then send exactly this, and nothing else:

> 1. Open a new **private** chat in Nori Sessions, on the web.
> 2. Paste this:
>
> ```text
> Connect Nori TV from the MCP catalog (nori-tv) as my personal integration, and give me the link to approve it. If it is not in the catalog, use https://tv-mcp.noriagentic.com/mcp/connector with OAuth. Once I approve, ask me for the code on my TV and pair it right away.
> ```
>
> 3. Approve the link it gives you, then type in the code on your TV when it asks.
>
> Tell me when it's paired, or if you get stuck.

## Only if they get stuck

Do not explain any of this up front.

| Problem | Do |
|---|---|
| They do not have Nori Sessions | It needs an account in an organization that uses it. Offer "something else" instead |
| They do not know the address | `https://ORGANIZATION.norisessions.com`, with the name of their organization |
| The chat refuses to pair | It must be a private chat on the web. Slack, shared chats and terminals do not work |
| The Nori TV tools are missing after they approve | Start a new private chat and paste: "Pair my Nori TV. Ask me for the code." |
| The code does not work | It lasts five minutes. Use the one on the TV now |
| The TV shows no code | In Nori TV, open **Settings** and choose **Add new link** |
| The chat cannot add the integration | Use the steps in [Connect your agent](../README.md#nori-sessions) |

## When they say it is paired

If you can still reach the TV, check that its Settings list the new link. Do not ask them to turn debugging back on for this. Then finish in one line.
