# Link a TV to Nori cloud

This lets the user's agents in Nori Sessions send to the TV. Nori TV must be installed and open first.

**Another agent finishes this.** Sessions pairs a TV only from a private web chat, so that the TV can show who paired it. You prepare the user and the TV. The agent in that chat does the rest.

## What the user needs

- A Nori account in an organization that uses Nori Sessions. They sign in at `https://ORGANIZATION.norisessions.com`. If they do not have one, say that this choice needs it, and stop.
- A new **private web chat** there. Pairing does not work from Slack, from a shared chat or from a terminal.

## What you do

1. Make sure that the TV shows **Pair with this TV** and a code. If it already has links, the user opens **Settings** in Nori TV and chooses **Add new link**.
2. Give the user the message below to paste, in a block that is easy to copy.
3. Tell them what comes next, in one or two sentences: they approve **Connect Nori TV** once in the browser, then type the code from the TV into the chat when that agent asks for it. A code lasts five minutes, and the TV then shows a new one.

```text
Connect Nori TV and pair it with my TV.

1. Check whether a Nori TV integration is already connected for me. If it is, use it.
2. If not, add it as a personal MCP integration, with the "nori-tv" entry in the MCP catalog. If the catalog does not list it, add a custom server with integration ID "nori-tv", server URL https://tv-mcp.noriagentic.com/mcp/connector and OAuth sign-in, without a client ID.
3. Give me the link to approve it, and wait until I have.
4. Ask me for the eight-character code on my TV and a name for the connection. Then pair the TV at once, because a code lasts five minutes.
5. Check that the TV is connected, and offer to send it a test picture.

If the Nori TV tools are not available in this chat after I approve, tell me to start a new private web chat, and what to paste there.
```

**Leave the pairing code out of the message.** A code lasts five minutes, and the user first has to open the chat and approve the connector. By then the code would often be dead. The agent in the chat asks for the code on the TV when it is ready to use it, so you do not need it.

## Check it

When the user says that it is paired, and you can still reach the TV, read its screen. Settings lists the new link by the name they gave it. If the chat could not add the integration, use the steps for a person in [Connect your agent](../README.md#nori-sessions).

If you asked the user to turn off debugging already, do not ask them to turn it on again just for this check. A picture on the TV is proof enough.
