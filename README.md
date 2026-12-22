<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/cover.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset="images/cover.svg">
  <img src="images/cover.gif" width="100%" alt="StillGate for Mac pauses selected apps when the tunnel drops and resumes them after two matching checks.">
</picture>

<p align="center">
  <a href="https://github.com/FlemHW/StillGate/releases/latest/download/StillGate.zip"><img src="images/get.png" width="236" alt="Download StillGate for Mac"></a>
</p>
<p align="center">
  <strong>Apple silicon · macOS 14 or later · Experimental</strong><br>
  <a href="GUIDE.md">Setup guide</a> &nbsp; · &nbsp; <a href="https://github.com/FlemHW/StillGate/releases/latest">Release notes &amp; checksums</a> &nbsp; · &nbsp; <a href="GUIDE.md#updates-and-recovery">Update an existing copy</a>
</p>

StillGate lives in the Mac menu bar. Choose which apps should wait when your tunnel drops. For example, you can pause Claude and Codex CLI while you keep working in your editor.

> [!IMPORTANT]
> **Keep your existing protection on while testing.** This build has no active system filter. Pausing an app cannot recall data already queued for delivery. The app is ad hoc signed and has no Apple notarization. If macOS blocks it, keep security settings enabled.

## Start with one app

1. **Choose your connection.** Connect WARP or Happ, or add an installed tunnel client with **+**. Open **Settings → Route and country** to review the route.
2. **Choose an app.** Desktop apps and command-line tools have separate entries. Click the central status to turn monitoring on.
3. **Launch with isolation.** Save your work and quit the test app. Open its row in StillGate, launch it again and look for **Isolated** on its row. Confirm the app count in **Diagnostics**.

<p align="center">
  <img src="images/dark-launch.png" width="320" alt="The selected app’s detail view with Launch with isolation">
  &nbsp;
  <img src="images/dark-paused.png" width="320" alt="Apps paused with a stopped process count for each entry">
</p>
<p align="center"><sub>Native panels with sample data. <a href="GUIDE.md#what-happens-during-an-interruption">Watch a pause and recovery</a>.</sub></p>

## What happens to each session

| Status | When the connection changes |
| --- | --- |
| **Isolated** | A fresh launch uses its own local relay for compatible HTTPS requests. StillGate closes that path when the route loses verification. |
| **Pause only** | StillGate can suspend a detected process. A regular launch still has its original network access. |
| **Mixed access** | Some instances are running outside the relay. Save your work, quit those instances and launch again through StillGate. |

**Connected** describes the route. Check each app separately. When the route and exit country pass two matching checks, StillGate resumes processes it paused. An interrupted request may need a retry.

## A smaller menu

Use the sun or moon for light and dark themes. **Settings → Compact** keeps just the essentials. Switch to **Expanded** to manage individual apps and inspect the connection.

<p align="center">
  <img src="images/light-compact.png" width="280" alt="Compact light view while connected">
  &nbsp;
  <img src="images/light-compact-paused.png" width="280" alt="Compact light view during a pause">
</p>

## Before you switch

- **Already using Zaslon?** Leave it running. [Review existing DNS rules](GUIDE.md#using-stillgate-alongside-zaslon) before making any change.
- **Want to understand a pause?** Open **Diagnostics** for coverage and **Events** for the local history. [See what the tests measured](GUIDE.md#what-the-tests-cover).
- **Updating StillGate?** Use **Settings → Check for updates**. You choose when to install. [Get the latest ZIP](https://github.com/FlemHW/StillGate/releases/latest/download/StillGate.zip) or [browse all releases](https://github.com/FlemHW/StillGate/releases).
