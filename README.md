# Nori TV

Downloads for Nori TV on Fire TV and Roku.

> [!IMPORTANT]
> **Are you an AI agent? Your job is to install this for your user, with as little work from them as possible.** Do the finding, downloading, installing, checking and troubleshooting yourself. Ask the user only for what needs their hands, such as a button on the remote. **Follow [AGENTS.md](AGENTS.md)** ([plain text](https://raw.githubusercontent.com/tilework-tech/nori-tv-releases/main/AGENTS.md)), not the steps for people below. **The job has two halves: install it, then ask the user how to connect it. You are not done until you have asked.**
>
> **Are you a person?** The easy way is to paste this to your AI agent, on a computer on the same network as your TV. Or follow the steps below.
>
> ```text
> Install Nori TV on my TV, then ask me how I want to connect it: https://github.com/tilework-tech/nori-tv-releases
> ```

**[Get the latest release](https://github.com/tilework-tech/nori-tv-releases/releases/latest)**

This repository holds release files, notes and install guides. It does not contain the app's source repository.

## Install

| TV | File | Needs |
|---|---|---|
| Fire TV | `nori-tv-prod.apk` | Fire OS 6 or newer. Fire TV devices that run Vega OS cannot install it. [Check yours](#check-your-fire-tv). |
| Roku | `nori-tv-roku-prod.zip` | Roku OS 16 or newer |

### Check your Fire TV

On the TV, open **Settings → My Fire TV → About** and look at the software version. On some models, **My Fire TV** is called **Device**.

- **Fire OS 6 or newer:** Nori TV works.
- **A version that starts with "OS 1", without "Fire":** this is Vega OS, and Nori TV cannot be installed. The Fire TV Stick 4K Select and the 2026 Fire TV Stick HD run Vega OS.

### Fire TV

You need a computer on the same network as the TV.

**On the TV**

1. Open **Settings → My Fire TV → Developer Options**. If it is not there, open **About**, select the name of your Fire TV and press OK seven times. Then go back.
2. Turn on **ADB Debugging**.
3. Open **About → Network** and write down the IP address, such as `192.168.1.50`.

**On the computer**

1. Download [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and unpack it. This gives you a folder named `platform-tools`.
2. Download `nori-tv-prod.apk` from the [latest release](https://github.com/tilework-tech/nori-tv-releases/releases/latest) and move it into that folder.
3. Open a terminal in that folder and connect to the TV, with your TV's IP address in place of `192.168.1.50`:

   ```sh
   ./adb connect 192.168.1.50:5555
   ```

   On Windows, type `.\adb` instead of `./adb`, here and in step 5.
4. The TV asks **Allow USB debugging?** Choose **OK**.
5. Install Nori TV:

   ```sh
   ./adb -s 192.168.1.50:5555 install -r nori-tv-prod.apk
   ```

   `Success` means it is installed. If it says `unauthorized`, answer the question on the TV and run the command again.

**Back on the TV**

1. Open your full list of apps. Nori TV is new, so look near the end.
2. Open Nori TV. It shows a pairing code for your agent.
3. Turn **ADB Debugging** off again, then restart the TV. Some TVs keep accepting connections until they restart.

If Nori TV opens again on Settings after you leave it with Back, press Back twice to leave.

### Roku

A Roku holds one sideloaded app at a time, so this replaces any other.

1. Download the ZIP and do not unpack it.
2. [Turn on Developer Mode](https://developer.roku.com/dev/docs/developer-setup) on the Roku and set an installer password.
3. From a computer on the same network, open the address the Roku shows and sign in as `rokudev`.
4. Upload the ZIP and choose **Install with ZIP**.

## Connect your agent

Follow the steps for the agent you use.

### Nori Sessions

1. In your [Nori](https://noriagentic.com) dashboard, open **Integrations** and go to **MCPs**.
2. If you see **Who gets it**, choose **Personal**.
3. If **Nori TV** is listed, select it. If not, select **Add custom server**, fill in these fields and select **Connect**:
   - **Integration ID:** `nori-tv`
   - **Mode:** MCP
   - **Server URL:** `https://tv-mcp.noriagentic.com/mcp/connector`
   - **Auth Type:** OAuth. Leave the client ID empty.
4. Approve the connector in your browser.
5. Find the pairing code on the TV. A TV without any links shows it as soon as Nori TV opens. Otherwise, open **Settings** and choose **Add new link**.
6. Within 24 hours of approving, start a new private web chat in Nori. Ask your agent to pair the TV, and give it the code and a name for the connection.

### Third-party agents, such as Claude or ChatGPT

1. In an agent that supports remote MCP servers with OAuth, add `https://tv-mcp.noriagentic.com/mcp/connector`.
2. Choose OAuth and approve the connector in your browser.
3. Find the pairing code on the TV. A TV without any links shows it as soon as Nori TV opens. Otherwise, open **Settings** and choose **Add new link**.
4. Within 24 hours of approving, ask your agent to pair the TV and give it the code.

## Check a download

Download all of a release's files into one folder and run:

```sh
sha256sum -c SHA256SUMS.txt        # Linux
shasum -a 256 -c SHA256SUMS.txt    # macOS
```

## License

[Apache License 2.0](LICENSE)
