# Install on a Roku

A Roku installs the ZIP through its own developer page. The user turns on Developer Mode with the remote. You do the rest.

| | |
|---|---|
| File | `nori-tv-roku-prod.zip`, never unpacked |
| Needs | Roku OS 16 or newer |
| App ID once installed | `dev` |

## 1. Check it

[Find the Roku](network.md) and read `http://ROKU_IP:8060/query/device-info`: `software-version` must be 16 or more, and `developer-enabled` says whether Developer Mode is on. An older Roku may have an update under **Settings → System → Software update**.

If port 8060 refuses you or answers 403, ask the user to open **Settings → System → Advanced system settings → Control by mobile apps → Network access** and choose **Permissive** or **Enabled**. You can install without it, but you cannot open the app or check it.

**A Roku holds one sideloaded app at a time.** Look for the app with ID `dev` in `/query/apps`. If it is there and is not Nori TV, ask before you replace it.

## 2. Turn on Developer Mode

If it is off, this takes the user and their remote:

1. Press **Home** three times, **Up** twice, then **Right, Left, Right, Left, Right**.
2. Choose **Enable installer and restart**, and accept the agreement.
3. Set a password. Suggest a simple new one that they use nowhere else, and ask them to tell you what it is. If they would rather keep it to themselves, open the page in step 3 for them and let them upload the file.

The Roku restarts. Poll port 80 until it answers.

If Developer Mode is on but nobody knows the password, the same button sequence lets them set a new one.

## 3. Install

`http://ROKU_IP/` uses HTTP digest sign-in, with the user name `rokudev`. For example:

```sh
curl --digest -u rokudev:PASSWORD -F mysubmit=Install -F archive=@nori-tv-roku-prod.zip http://ROKU_IP/plugin_install
```

**Read the page that comes back.** The Roku answers 200 even when it refuses the file. `Install Success` or `Identical to previous version` means that it worked. `401` means the password is wrong.

## 4. Open it and read the screen

The Roku usually opens the app by itself. Otherwise send `POST http://ROKU_IP:8060/launch/dev`. `/query/active-app` tells you whether it is in front, and `/query/apps` gives its version.

To see the screen, post `mysubmit=Screenshot` to `/plugin_inspect` with the same sign-in, then get the `pkgs/dev.jpg` or `pkgs/dev.png` address that the page names.

A TV without links shows **Pair with this TV** and an eight-character code. A TV that kept its links shows its latest picture or Settings. Either one means that the app works.

## 5. Go back and ask the question

**You are not done. Now [ask how to connect it](../AGENTS.md#4-ask-how-to-connect-it).**

Leave Developer Mode on. **Turning it off removes Nori TV,** and installing another sideloaded app replaces it. Tell the user this when you help them connect, not before the question.
