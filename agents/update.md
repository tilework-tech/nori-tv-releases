# Update Nori TV

Installing the latest release over an older one keeps the TV's links and pictures.

**Most updates do not need this.** New screens reach the TV by themselves, and the viewer accepts them with the **Update** button in the app. A new release is needed only when the installed app itself changes.

## Before you install

1. Reach the TV as in the guide for the device: [Fire TV](fire-tv.md) or [Roku](roku.md). On a Fire TV, debugging was probably turned off after the first install, so the user has to turn it on again.
2. Read the version on the TV. Compare it with the tag of the [latest release](https://github.com/tilework-tech/nori-tv-releases/releases/latest).

| On the TV | Do |
|---|---|
| Older than the latest release | Update it |
| The same | Nothing to install. Open it, check that it works, and say that it is up to date |
| Newer than the latest release | **Leave it.** It is a test build. Say so |
| Not installed | Ask the user whether to install it |

## Install

Follow the install step of the guide for the device. **Never uninstall the app to update it:** that deletes the links and pictures.

- **Fire TV:** `install -r` replaces the app and keeps its data. `INSTALL_FAILED_UPDATE_INCOMPATIBLE` means that the copy on the TV was signed differently. Stop, explain that the only way on is to delete it with its links, and let the user decide.
- **Roku:** uploading the new ZIP replaces the app. It takes the developer password. Tell the user first that they may have to pair again, because keeping links through an update is not confirmed on a Roku.

## Check it

Confirm the new version, open the app and read its screen. A TV that had links must not show **Pair with this TV**. If it does, tell the user that the links were lost and offer to pair again.

**If the TV has no links,** it cannot show anything yet. Send the question in [ask how to connect it](../AGENTS.md#4-ask-how-to-connect-it).

**If it has links,** say in one line that it is up to date. If you had them turn on debugging, add: "Turn **ADB Debugging** off and restart the TV." Do not wait for it.
