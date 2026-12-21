![StillGate for macOS 14 and later on Apple silicon. The connected panel shows three selected apps.](images/cover.png)

**[Get the Mac beta](https://github.com/FlemHW/StillGate/releases/tag/v0.8.19)** &nbsp; · &nbsp; [First launch](GUIDE.md) &nbsp; · &nbsp; [Release history](https://github.com/FlemHW/StillGate/releases)

StillGate lives in the Mac menu bar. Choose the apps that should pause if your tunnel drops. Once the route and exit country pass two matching checks, StillGate resumes the processes it paused.

- **Pick individual apps.** Choose desktop apps and command-line tools separately. Keep your connection client running.
- **Launch with isolation.** Give a fresh session a local relay for compatible HTTPS traffic. StillGate closes that relay when it loses the verified route.
- **Check each session.** Diagnostics shows which apps are isolated. Local history helps explain a pause and the recovery that followed.

> [!IMPORTANT]
> **Beta 0.8.19 · Apple silicon · macOS 14 or later.** This build has no active system filter. Pausing an app cannot recall data already queued for delivery. Keep your existing protection enabled while testing. The app is ad hoc signed and has no Apple notarization. If macOS blocks it, leave system security settings enabled.

## Inside the app

<p align="center">
  <img src="images/dark-launch.png" width="320" alt="An app’s detail view with the Launch with isolation button">
  &nbsp;
  <img src="images/dark-paused.png" width="320" alt="Apps paused with the stopped process count beside each app">
</p>

<p align="center"><sub>Native panels with sample data. Click a screenshot to see it at full size.</sub></p>

**New to StillGate?** [Set up one app and check its status](GUIDE.md). The guide also covers [updates and recovery](GUIDE.md#updates-and-recovery).
