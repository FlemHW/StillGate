# StillGate 0.8.19 (beta)

StillGate runs on Apple silicon Macs with macOS 14 or later.

This beta checks which app owns a local proxy port before connecting. If macOS can’t confirm the owner, StillGate keeps that route closed. Use the system tunnel in that case. Isolated Codex desktop launches now get the local proxy settings explicitly.

Launch selected apps through StillGate. Already open apps keep their existing network permissions. Keep your current protection enabled while testing.

This build has no active system filter and cannot guarantee zero packet leaks. It is ad hoc signed and has no Apple notarization. macOS may block it. Leave your Mac’s security settings enabled.
