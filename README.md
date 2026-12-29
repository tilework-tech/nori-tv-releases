# Nori TV

Downloads for Nori TV on Fire TV and Roku.

**[Get the latest release](https://github.com/tilework-tech/nori-tv-releases/releases/latest)**

This repository holds release files and notes only. It does not contain the app's source repository.

## Install

| TV | File | Needs |
|---|---|---|
| Fire TV | `nori-tv-prod.apk` | Android-based Fire OS 6 or newer. Fire TV devices that run Vega OS cannot install it. |
| Roku | `nori-tv-roku-prod.zip` | Roku OS 16 or newer |

### Fire TV

1. On a computer, install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and download the APK.
2. On the Fire TV, [turn on ADB Debugging](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device) and find its IP address under **About → Network**.
3. With both on the same network, run these commands and approve the prompt on the TV:

   ```sh
   adb connect TV_IP:5555
   adb -s TV_IP:5555 install -r nori-tv-prod.apk
   ```

4. Open Nori TV, then turn ADB Debugging off.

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
5. On the TV, open **Settings → Show pairing code**.
6. Within 24 hours of approving, start a new private web chat in Nori. Ask your agent to pair the TV, and give it the code and a name for the connection.

### Third-party agents, such as Claude or ChatGPT

1. In an agent that supports remote MCP servers with OAuth, add `https://tv-mcp.noriagentic.com/mcp/connector`.
2. Choose OAuth and approve the connector in your browser.
3. On the TV, open **Settings → Show pairing code**.
4. Within 24 hours of approving, ask your agent to pair the TV and give it the code.

## Check a download

Download all of a release's files into one folder and run:

```sh
sha256sum -c SHA256SUMS.txt        # Linux
shasum -a 256 -c SHA256SUMS.txt    # macOS
```

## License

[Apache License 2.0](LICENSE)
