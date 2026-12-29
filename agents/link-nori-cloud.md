# Link a TV to Nori Sessions

This lets the user's agents in Nori Sessions send to the TV. An agent in a private Nori Sessions web chat does the pairing. You hand the user over to it.

## Send this

Make sure that the TV shows **Pair with this TV**. Then send exactly this. Add only the line about turning ADB off from [step 5](../AGENTS.md#5-connect-it), if it applies:

> 1. Open a new **private** chat in Nori Sessions, on the web.
> 2. Paste this:
>
> ```text
> Connect Nori TV from the MCP catalog (nori-tv) as my personal integration, and give me the link to approve it. If it is not in the catalog, use https://tv-mcp.noriagentic.com/mcp/connector with OAuth. Once I approve, ask me for the code on my TV and pair it right away. Then send the page at https://raw.githubusercontent.com/tilework-tech/nori-tv-releases/main/agents/welcome.html to the TV as HTML, exactly as it is, and switch the TV to its display.
> ```
>
> 3. Approve the link it gives you, then type in the code on your TV when it asks.
>
> Jiro shows up on your TV when it works. Tell me if you get stuck.

## Only if they get stuck

Do not explain any of this up front.

| Problem | Do |
|---|---|
| They do not have Nori Sessions | It needs an account in an organization that uses it. Offer "something else" instead |
| They do not know the address | `https://ORGANIZATION.norisessions.com`, with the name of their organization |
| The chat refuses to pair | It must be a private chat on the web. Slack, shared chats and terminals do not work |
| The Nori TV tools are missing after they approve | Start a new private chat and paste: "Pair my Nori TV. Ask me for the code." |
| It paired, but the TV does not show Jiro | Open Nori TV on the TV. If he is still not there, paste in the chat: "Send the welcome page again and switch the TV to its display." |
| The code does not work | It lasts five minutes. Use the one on the TV now |
| The TV shows no code | In Nori TV, open **Settings** and choose **Add new link** |
| The chat cannot add the integration | Use the steps in [Connect your agent](../README.md#nori-sessions) |

## When it works

The agent in the chat sends [a welcome page](welcome.html) with Jiro, and the TV shows it. That is the proof that the link works, so there is nothing for you to check. Do not ask them to turn debugging back on. Finish in one line.
