# Install on a Fire TV

You install the APK with `adb`. The user turns on one setting and accepts one prompt. You do the rest.

| | |
|---|---|
| File | `nori-tv-prod.apk` |
| Application ID | `com.noriagentic.tv` |
| Activity | `com.noriagentic.tv/com.norisessions.tv.MainActivity` |
| Needs | Fire OS 6 or newer (API 25) |

## 1. Get adb

Use the `adb` that is installed. Otherwise unpack Google's Platform-Tools in a folder of your own. It needs no installer or administrator rights:

`https://dl.google.com/android/repository/platform-tools-latest-{windows,darwin,linux}.zip`

## 2. Make sure debugging is on

[Find the TV](network.md), then try port 5555. If it is open, skip to step 3. An open port does not prove that the switch is on: `settings get global adb_enabled` gives `0` when it is off, once you are connected.

If it is refused, ADB Debugging is off. **Nothing you can send over the network turns it on,** so take the user through it, one step at a time:

1. On the TV, open **Settings → My Fire TV**. Some models call it **Device & Software** or **Device**.
2. Open **Developer Options**. If it is not in the list, open **About**, highlight the name of the Fire TV and press the middle button seven times. Go back, and it is there.
3. Turn on **ADB Debugging**.

Poll port 5555 while they do this, and go on as soon as it opens.

**Is it a Vega TV?** Vega OS asks for an Amazon developer account and a six-digit code when you turn on its Developer Mode, and the software version under **About** starts with "OS 1" instead of "Fire OS". Stop there: there is no build for it.

## 3. Connect

`adb connect TV_IP:5555`, then read `adb devices`. Name this TV with `-s TV_IP:5555` in every command, because the user may have other devices.

| State | Do |
|---|---|
| `device` | Go on |
| `unauthorized` | The TV shows **Allow USB debugging?** Ask the user to tick **Always allow from this computer** and choose **OK**. If the prompt is gone, disconnect and connect again to bring it back. If it never comes, run `adb kill-server` and connect again |
| `offline` | The TV slept, or the connection is old. Disconnect, ask them to wake the TV if needed, and connect again |

## 4. Check before you change anything

- `getprop ro.build.version.sdk` must be 25 or more. `getprop ro.build.version.name` gives the Fire OS version.
- `dumpsys package com.noriagentic.tv` tells you whether Nori TV is there, and its `versionName`. If it is the latest release, do not install it again. Go on to step 6.
- `dumpsys window | grep mCurrentFocus` tells you what is on the screen. A launcher or a screensaver (`DreamActivity`) means that nobody is watching. So does `null` when `dumpsys power | grep mWakefulness=` says `Asleep`.

## 5. Install

`adb -s TV_IP:5555 install -r nori-tv-prod.apk`. It keeps the links and pictures of an older version, and does not interrupt what is playing.

| Failure | Cause and fix |
|---|---|
| `INSTALL_FAILED_VERSION_DOWNGRADE` | A newer version is installed. Leave it, and tell the user |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | A copy with another signature. Uninstalling it deletes its links and pictures, so ask first |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE` | The TV is full. Ask the user which app they can do without |
| `INSTALL_FAILED_OLDER_SDK` | The system is too old. There is no build for it |
| `INSTALL_PARSE_FAILED…` | A damaged download. Check its SHA-256 and get it again |
| The install hangs | Ask the user whether the TV shows a prompt |

Confirm it with `dumpsys package com.noriagentic.tv | grep versionName`.

## 6. Open it and read the screen

If nobody is watching, or the user says it is fine:

- Open it: `am start -n com.noriagentic.tv/com.norisessions.tv.MainActivity`. If the TV sleeps, send `input keyevent KEYCODE_WAKEUP` first. Give a first start about ten seconds.
- Read it: `uiautomator dump /sdcard/w.xml`, then `cat` and delete that file. Or take a picture with `adb exec-out screencap -p` and look at it.

A TV without links shows **Pair with this TV** and an eight-character code. A TV that kept its links shows its latest picture or Settings. Either one means that the app works.

If it says that it cannot reach the service, check the TV's own internet connection first.

If they ask where Nori TV is later: in their full list of apps, near the end. They can move it to the front.

## 7. Go back and ask the question

Run `adb disconnect TV_IP:5555`. **You are not done. Now [ask how to connect it](../AGENTS.md#4-ask-how-to-connect-it).** Do not ask them to turn ADB off before that question.

**Turning ADB off comes dead last,** once the TV is connected, because you need it to troubleshoot. You cannot turn it off for them, and the TV keeps accepting connections until it restarts, even when the switch says off. So never wait for port 5555 to close. The restart is under **Settings → My Fire TV → Restart**.

## Without a computer

When no computer on the TV's network can run `adb`, the user can install it on the TV itself. This takes them more work, so prefer `adb`.

1. Install **Downloader** (by AFTVnews) from the Amazon Appstore.
2. Under **Developer Options → Install unknown apps**, allow **Downloader**. Older versions have one switch: **Apps from Unknown Sources**.
3. In Downloader, enter `github.com/tilework-tech/nori-tv-releases/releases/latest/download/nori-tv-prod.apk` and choose **Install**.
4. Turn that permission off again.

## Android TV and Google TV

The same APK and `adb` commands apply. Tell the user first that releases are not tested on these devices.

- Developer options: **Settings → System → About**, or **Device Preferences → About**, then press OK on **Build** seven times.
- Android 11 or newer often has **Wireless debugging** in place of port 5555. Choose **Pair device with pairing code** there, run `adb pair TV_IP:PAIR_PORT`, then `adb connect TV_IP:PORT` with the port on the main Wireless debugging screen. The two ports differ and change.
- Older devices use **USB debugging** or **Network debugging**, on port 5555.
