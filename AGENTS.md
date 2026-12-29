# Install Nori TV for your user

You were given this repository because your user wants Nori TV on their TV. **Do the whole job yourself, with as little work from them as possible.** Start now. They do not need to read anything here.

If they asked you to update Nori TV, follow [the update guide](agents/update.md) instead of the steps below.

Nori TV is an app that lets an AI agent put pictures and pages on a TV. Your job is to get the app installed and open on the TV.

## How to work

- **You do the work.** Find the TV, get the tools, download, check, install, open, read the screen and confirm the result yourself.
- **You do the troubleshooting.** When something fails, find the cause, fix it and retry. Do not hand the user an error message, a command to run or a list of things to try.
- **Ask the user only for what you cannot do:** pressing buttons on their remote, answering a prompt on the TV, choosing between TVs, and approving something that removes or replaces what they have.
- **When you need them,** give one short action at a time, in the words the TV shows. Say what they should see next. Then check for the result yourself, by polling, instead of asking whether it worked.
- **Do not ask what you can find out.** The TV's address, model and system are usually on the network. See [finding the TV](agents/network.md).
- **Respect the TV.** Someone may be watching it. Look before you open an app or press a key, and ask first if it is in use. Touch only the TV your user means.
- **Tell them early if it cannot work,** and what would.

## 1. Pick the build

The device that runs the apps counts, which may be a stick or box plugged into the TV.

| Device | Build | Guide |
|---|---|---|
| Fire TV stick, box or television with Fire OS 6 or newer | `nori-tv-prod.apk` | [Fire TV](agents/fire-tv.md) |
| Roku player or Roku TV with Roku OS 16 or newer | `nori-tv-roku-prod.zip` | [Roku](agents/roku.md) |
| Android TV or Google TV with Android 7.1 (API 25) or newer | `nori-tv-prod.apk`. It should work, but releases are not tested on these. Say so first | [Fire TV](agents/fire-tv.md#android-tv-and-google-tv) |
| Fire TV with **Vega OS**, such as the Fire TV Stick 4K Select and the 2026 Fire TV Stick HD | None. It cannot run Android apps | |
| Samsung (Tizen), LG (webOS), VIDAA, Apple TV, cast-only Chromecast, anything older than the above | None | |

**No build for their device?** Say so plainly, and do not try to work around it. Any TV with a free HDMI port can run Nori TV from a supported Roku or Fire TV device. Check that a model runs Fire OS, not Vega OS, before you suggest it: new Fire TV sticks run Vega OS.

## 2. Get the release

These addresses always give the latest release:

```
https://github.com/tilework-tech/nori-tv-releases/releases/latest/download/nori-tv-prod.apk
https://github.com/tilework-tech/nori-tv-releases/releases/latest/download/nori-tv-roku-prod.zip
https://github.com/tilework-tech/nori-tv-releases/releases/latest/download/SHA256SUMS.txt
```

Compare the file's SHA-256 with `SHA256SUMS.txt` before you install it. Keep the ZIP as it is. Read the [release notes](https://github.com/tilework-tech/nori-tv-releases/releases/latest) for known issues.

## 3. Install it

Follow the guide for the device. If you cannot reach the TV, use [finding and reaching the TV](agents/network.md).

If you do not run on the user's own network, for example in a cloud session, you cannot install it from there. Say so at once. Offer the [install without a computer](agents/fire-tv.md#without-a-computer) for a Fire TV, or ask them to give this repository to an agent on a computer at home.

## 4. Finish

You are done when all of this is true, or you have told the user which part is not and why:

- Nori TV is installed, and you confirmed its version on the TV.
- It opens, and you saw its first screen.
- Debugging that was turned on for this is off again, on a Fire TV or Android TV, and you checked that the TV refuses connections.

## 5. Offer to connect it

Nothing can send to the TV until it is connected. Send only this, as your last message, and wait for the answer:

> **Nori TV is installed on [the TV's name]. One step left: how do you want to connect it?**
> 1. Nori CLI
> 2. Nori Cloud
> 3. Something else
> 4. Neither

- **Nori CLI:** leave this choice out unless you have the tool `link_nori_tv`. Read the code from the TV screen, or ask for it, then call the tool with the code and a short name for the TV. When it works, tell them that Jiro is on the TV, and to restart Nori CLI once before they send anything.
- **Nori Cloud**, their agents in Nori Sessions: follow [link to Nori cloud](agents/link-nori-cloud.md).
- **Something else**, such as Claude or ChatGPT: ask which agent they use, then help them with [Connect your agent](README.md#third-party-agents-such-as-claude-or-chatgpt).
- **Neither:** stop. The TV shows its pairing code whenever they are ready.

Do not set up a connector or pair the TV without asking. If you were given your own instructions about this question, follow those.

## Keep it short

The user is looking at their TV, not reading a report.

- **Give only the next step.** Do not explain what could go wrong. Say "Tell me if you get stuck", and help if they do.
- Report the result, not the steps. Leave out versions, addresses, checksums and what you did not change.
- Your last message is at most three short lines. If debugging has to be turned off, that is one of them. If it was on before you came, say so in that line and leave it to them.
- The app may offer an **Update** button right after an install. That is normal. Do not press it, and do not bring it up unless they ask.
