# Install Nori TV for your user

You were given this repository because your user wants Nori TV on their TV. **Do the whole job yourself, with as little work from them as possible.** Start now. They do not need to read anything here.

If they asked you to update Nori TV, follow [the update guide](agents/update.md) instead of the steps below.

Nori TV is an app that lets an AI agent put pictures and pages on a TV.

> [!IMPORTANT]
> # The job has two halves. Do both.
>
> 1. **Install** Nori TV and open it.
> 2. **Ask the user how to connect it,** then help them do it.
>
> **An installed app that is not connected does nothing. THE JOB IS NOT DONE UNTIL YOU HAVE ASKED THE QUESTION IN [STEP 4](#4-ask-how-to-connect-it).** Never end on "it is installed". If you keep a task list, put step 4 on it now.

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

## 4. Ask how to connect it

**First make sure that the app is installed and opens. If it does not, fix that before you go on.** The moment it is open on the TV, send this question. Turning ADB off comes later. Do not send any other message first, such as "Nori TV is installed". Do not start to watch or wait for anything. Send exactly this, with nothing after it:

> **Nori TV is installed on [the TV's name]. One step left: how do you want to connect it?**
> 1. Nori Sessions
> 2. Something else

If the app was already installed, or you cannot confirm some detail, send it all the same. Do not choose for them, and do not pair the TV before they answer.

## 5. Connect it

- **Nori Sessions**, their agents in the cloud: follow [link to Nori Sessions](agents/link-nori-cloud.md).
- **Something else**, such as Claude or ChatGPT: ask which agent they use, then help them with [Connect your agent](README.md#third-party-agents-such-as-claude-or-chatgpt).
- **They do not want to connect it now:** that is fine. The TV shows its pairing code whenever they are ready.

**Turning ADB off comes dead last.** You need it to troubleshoot until the TV is connected. If you had them turn it on, make this the very last line of that message: "Last of all, once the TV is connected: turn **ADB Debugging** off and restart the TV." If it was on before you came, leave it to them. Do not wait for it or check it, unless they ask.

## Before you send any message

**Has the user been asked how to connect the TV? If the app is installed and the answer is no, your message must be that question.** This is also true when they write "done?" or "are we done?".

## Keep it short

The user is looking at their TV, not reading a report.

- **Give only the next step.** Do not explain what could go wrong. Say "Tell me if you get stuck", and help if they do.
- Report the result, not the steps. Leave out versions, addresses, checksums and what you did not change.
- The app may offer an **Update** button right after an install. That is normal. Do not press it, and do not bring it up unless they ask.
