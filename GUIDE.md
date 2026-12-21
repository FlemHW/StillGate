# Start with one app

[Back to StillGate](README.md) · [Version 0.8.19 for Mac](https://github.com/FlemHW/StillGate/releases/tag/v0.8.19)

Try an app you can safely close. Save your work first. Keep your existing protection on for the entire test. The screenshots use sample data.

## Before you open StillGate

You need an Apple silicon Mac running macOS 14 or later and a working tunnel. This beta has no active system filter. It cannot guarantee that every packet stays inside the tunnel or that your exit country stays fixed.

Download `StillGate-0.8.19.zip` from the [beta release](https://github.com/FlemHW/StillGate/releases/tag/v0.8.19). Check the ZIP in Terminal before expanding it.

```sh
shasum -a 256 ~/Downloads/StillGate-0.8.19.zip
```

The expected SHA-256 is `d88b6ee2ca9c42c841ce43c6108c92a97b7eeafe713f1ce56b2987e976c4fcd5`. Stop if it differs. This checks the file against this release. It does not verify an Apple signing identity.

Expand the ZIP, move StillGate to Applications and open it. **macOS may block this ad hoc signed build.** It has no Apple notarization. If macOS blocks it, keep security settings enabled and wait for a notarized build.

## 1. Choose your connection

Connect your tunnel first. Open StillGate in the menu bar, click the gear and choose your client under **Connection**. Open **Route and country**, select **Tunnel** and save. The default remembers the first country confirmed twice. StillGate checks the exit through Cloudflare, which can see the address used for those checks.

<img src="images/light-route.png" width="338" alt="Route and country with Tunnel selected and automatic country detection">

## 2. Choose one app

In the expanded view, review the list and leave only your test app selected. Use **+** to add one. Desktop and command-line tools have separate entries. Selecting an editor can also pause its terminals and child processes.

Click the central status to turn monitoring on. Review the confirmation. A selected app can pause immediately. If Zaslon is open, StillGate leaves process pauses to it. Leave its DNS rules and process running during this test.

<img src="images/dark-ready.png" width="338" alt="The expanded panel with the connection, application list and Diagnostics button">

## 3. Start an isolated session

Save your work and quit the test app. Wait for a verified route. Open the app’s row and click **Launch with isolation**. If it is still open, **Reopen after quit** waits up to one minute for you to quit it yourself. A command-line tool opens a new Terminal session.

<img src="images/dark-launch.png" width="338" alt="Launch with isolation in the selected app’s detail view">

## 4. Check the app row

| Label | What to do |
| --- | --- |
| **Isolated** | Check **Diagnostics** for a verified route, the isolated app count and the direct connection test. |
| **Mixed access** | Save and quit remaining instances. Start the app again through StillGate. |
| **Pause only** | This session keeps its original network access. Relaunch it through StillGate for isolation. |

**Connected** describes the route. An app opened from the Dock or another shell may still have direct access. A successful local test does not cover every helper, system service or existing socket.

In isolation, compatible HTTPS traffic uses a local relay. Unsupported connections may fail. If the route is lost, the relay closes. A pause cannot recall bytes that the operating system already accepted. After recovery, a timed-out request may need a retry.

<img src="images/light-compact.png" width="280" alt="Compact view with the route connected">
<img src="images/light-compact-paused.png" width="280" alt="Compact view with apps paused">

## Updates and recovery

- Open **Settings → Check for updates** for stable releases. For a beta, use [GitHub Releases](https://github.com/FlemHW/StillGate/releases). Close isolated apps and resolve any pauses before an update. A signed update and Apple notarization are separate checks.
- If an app stays paused, restore the selected connection, then check **Diagnostics** and **Events**. Reopen StillGate after a crash so it can recover recorded pauses. Avoid resuming a regular app on an unverified route.
- Quit isolated apps before quitting StillGate. Reopen them through StillGate when you return. This beta does not start at login.

[Return to the overview](README.md)
