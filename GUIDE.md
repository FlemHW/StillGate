# Start with one app

[Back to StillGate](README.md) · [Latest download](https://github.com/FlemHW/StillGate/releases/latest/download/StillGate.zip) · [All releases](https://github.com/FlemHW/StillGate/releases)

Try an app you can safely close. Save your work and keep your existing protection on for the entire test. The screenshots and animations show an earlier interface with sample data.

## Before you open StillGate

You need an Apple silicon Mac running macOS 14 or later and a working tunnel. This experimental build has no active system filter. It cannot guarantee that every packet stays inside the tunnel or that your exit country stays fixed.

The download button gets the latest `StillGate.zip`. Open the [corresponding release](https://github.com/FlemHW/StillGate/releases/latest) and compare the result of this command with the line for `StillGate.zip` in `SHA256SUMS`.

```sh
shasum -a 256 ~/Downloads/StillGate.zip
```

For [0.8.23, build 71](https://github.com/FlemHW/StillGate/releases/tag/v0.8.23), both ZIP files have this SHA-256 value.

```text
81f14c050d36362debc9182234a90214dc1457f14d12b9196b4027e4835967ea
```

Stop if the value differs for your version. A matching checksum confirms that you downloaded the expected file. It does not establish an Apple signing identity.

Expand the ZIP, move StillGate to Applications and open it. **macOS may block this ad hoc signed build.** It has no Apple notarization. If macOS blocks it, keep security settings enabled and wait for a notarized build.

## 1. Choose your connection

Connect your tunnel first. Open StillGate in the menu bar, click the gear and choose your client under **Connection**. Open **Route and country**, select **Tunnel** and save. The default remembers the first country confirmed twice. StillGate checks the exit through Cloudflare, which can see the address used for those checks.

**Follow the active tunnel** is optional. With it enabled, StillGate can switch between configured clients when it finds one clear route that passes the country check. Leave it off if you want to use just one client.

<img src="images/light-route.png" width="338" alt="Route and country with Tunnel selected and automatic country detection">

## 2. Choose one app

In the expanded view, review the list and leave only your test app selected. Use **+** to add one. Desktop and command-line tools have separate entries. Selecting an editor can also pause its terminals and child processes.

Click the central status to turn monitoring on. Review the confirmation. A selected app can pause immediately. If Zaslon is open, StillGate leaves process pauses to it. Leave its DNS rules and process running during this test.

<img src="images/dark-ready.png" width="338" alt="The expanded panel with the connection, application list and Diagnostics button">

## 3. Choose a launch mode

Save your work and quit the test app. Wait for a verified route. Open the app row. Compatible apps and CLI tools offer **Launch with isolation**. A CLI opens a fresh Terminal session. Some desktop apps offer **Open through relay** for compatible HTTPS requests. They retain their original network permissions.

If the app is already running, **Reopen after quit** or **Use relay after quit** gives you one minute to quit it yourself.

<img src="images/dark-launch.png" width="338" alt="Launch with isolation in the selected app’s detail view">

## 4. Check the app row

| Label | What to do |
| --- | --- |
| **Isolated** | Check **Diagnostics** for a verified route, the isolated app count and the direct connection test. |
| **Mixed access** | Save and quit remaining instances. Start the app again through StillGate. |
| **Relay and pause** | The app has used the relay. Check for direct connections in **Settings → Diagnostics**. |
| **Pause on disconnect** | This session keeps its original network access. Use isolation if the app supports it. |

**Connected** describes the route. Open **Settings → Diagnostics** to check each app. An app opened from the Dock or another shell may be outside the relay. A successful local test does not cover every helper, system service or existing socket.

## What happens during an interruption

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/recovery.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset="images/recovery.svg">
  <img src="images/recovery.gif" width="100%" alt="The selected apps pause, StillGate checks the route twice, then resumes the processes it paused.">
</picture>

In isolation, compatible HTTPS traffic uses a local relay. The relay closes when the route loses verification. Unsupported connections may fail. A pause cannot recall bytes the operating system already accepted. After recovery, a timed-out request may need a retry.

Open **Events** to see when verification failed and when it recovered. For a closer look, compare the timestamps with the app’s status in **Diagnostics**. Local history helps explain a pause. It cannot show every packet.

## Using StillGate alongside Zaslon

With Zaslon open, normal monitoring leaves process pauses to Zaslon. StillGate can still run its isolated relays. Keep Zaslon enabled during evaluation. Disabling its protection while leaving it open can leave ordinary sessions without a pause controller.

If Diagnostics warns about DNS rules, **keep Zaslon running**. macOS may depend on its local listener for Claude and OpenAI domains. Quitting it can interrupt those services.

<details>
<summary>Review the optional DNS handoff</summary>

In normal mode, open **Settings → Diagnostics → Review DNS handoff**. Once the tunnel and local checks pass, choose who can use the relay. StillGate waits for Zaslon to quit. It never quits Zaslon or edits system DNS files.

**Selected apps only** can leave other apps and browsers without access to the affected domains. **All apps on this Mac** lets other local apps use the relay for those domains. Only selected apps pause in either mode. Quitting StillGate can interrupt access. Test your setup before enabling DNS handoff.

The relay reads the requested server name from the TLS handshake and forwards encrypted data. It does not decrypt the session. Other domains, direct IP traffic, delegated network requests and existing connections can fall outside this path.

</details>

## Updates and recovery

1. In 0.8.20, use **Settings → Check for updates**. In 0.8.23, open **Settings → Updates** and choose **Check now**. StillGate verifies the signed feed and archive.
2. Save your work and close selected apps before restarting StillGate. An active DNS handoff, open connections or paused processes can block a restart. Keep a working DNS service available before changing the handoff.
3. If you use observation mode or isolation without pauses, the update control is hidden. Use the [release page](https://github.com/FlemHW/StillGate/releases) to check versions. GitHub prereleases require a manual download.
4. If an app stays paused, restore the selected connection, then check **Diagnostics** and **Events**. After a crash, reopen StillGate so it can recover recorded pauses. Avoid resuming a regular app on an unverified route.

**Automatic updates** is optional in 0.8.23. When enabled, StillGate checks about once an hour and downloads signed updates in the background. A prepared update installs when you quit StillGate or confirm a restart. Protection stops during the restart. Wait for a verified connection before reopening selected apps. Launch isolated sessions through StillGate again.

## What the tests cover

During one WARP disconnect on a Mac running build 71, StillGate closed 39 relayed connections and resumed selected processes 1.1 seconds after WARP reported a healthy connection. This test had no independent packet capture.

The following checks used private test processes and controlled interruptions on one Apple silicon Mac.

| Check | Observed result |
| --- | --- |
| Direct connections from a test parent and child | The sandbox blocked TCP and UDP over IPv4 and IPv6. The assigned local relay remained reachable. |
| A busy local relay | None of 40 markers sent after the route was withdrawn reached the test receiver. |
| Client recovery | Claude Code, Codex CLI and the bundled Codex command-line tool completed controlled recovery tests with a local test service and WARP route checks. |
| DNS handoff on private ports | A separate unselected process was refused before lookup. Ten accepted TLS transfers closed on withdrawal. |
| Route changes | Nineteen degraded readings on a valid route kept the session open. Ambiguous routes and a change of country kept the relay closed. |

A separate 100-run simulation measured a median of about 0.5 ms from an injected interface mismatch to relay withdrawal. Two runs exceeded 1 ms. The longest took about 1.74 ms. This measures a local reaction after a simulated change. It cannot predict how quickly macOS reports a real outage.

Already queued bytes, other apps, helpers outside the launch tree and system services need separate testing. The desktop apps in the screenshots used sample data. No test here proves zero leakage or anonymity.

[Return to the overview](README.md)
