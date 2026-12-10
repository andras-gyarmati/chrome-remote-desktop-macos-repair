> **Archived 2026-12-10.** Not in active use; archived in the project triage. Kept for history and search.

# Chrome Remote Desktop macOS Repair

Repair helper for Chrome Remote Desktop Host on macOS when setup gets stuck at
`Starting...`, reverts to `Turn on`, or the local Mac does not remain online.

This script was built from a real troubleshooting run on macOS 26.5.1 with
Chrome Remote Desktop Host 149.0.7827.18.

Tracked upstream:

<https://issues.chromium.org/issues/522541850>

## Confirmed Root Cause

On macOS 13 and later, disabling **Google LLC** under:

```text
System Settings > General > Login Items & Extensions > App Background Activity
```

causes macOS Background Task Management to suppress
`org.chromium.chromoting`. `launchctl bootstrap` may still return success, but
the job disappears immediately and Chrome Remote Desktop remains stopped.

This was confirmed with an A/B test on the affected Mac:

- Google LLC off: the official host did not work.
- Google LLC on: the same installation and official LaunchAgent worked.

The setting can persist across uninstalling and reinstalling Chrome Remote
Desktop, so a reinstall alone may not fix it. Keep Google LLC enabled. See
[Chromium issue 522541850, comment 6](https://issues.chromium.org/issues/522541850#comment6).

## What It Fixes

- Restores Google's official `org.chromium.chromoting` LaunchAgent if an older
  version of this repair installed the wrapper.
- Repairs helper links and native messaging manifests.
- Starts the broker and official host agent.
- Detects when macOS accepts the LaunchAgent load request but immediately
  removes the job, then directs the user to the Google LLC setting.

## Usage

Install Chrome Remote Desktop Host first from:

<https://remotedesktop.google.com/access>

Then run:

```zsh
./repair-chrome-remote-desktop-macos.sh
```

For fewer prompts:

```zsh
./repair-chrome-remote-desktop-macos.sh --yes
```

Only after confirming Google LLC is enabled and the official agent still fails,
the old wrapper can be installed explicitly:

```zsh
./repair-chrome-remote-desktop-macos.sh --wrapper-fallback
```

The script requests administrator privileges through macOS, opens Login Items
and the required Privacy panes, repairs known broken files, restores Google's
official LaunchAgent, and starts the host.

When the native helper responds, the script also reports:

```text
Daemon state: STARTED
```

## Required macOS Permissions

Make sure `ChromeRemoteDesktopHost.app` is enabled in:

- Accessibility
- Screen & System Audio Recording
- Remote Desktop

The script opens these panes, but macOS still requires you to approve them manually.

## Avoid Re-registering Repeatedly

If the host does not appear online, first check the Google LLC setting and the
LaunchAgent. Re-running `Turn on` can create a new host registration and delete
the previous one, which removes the local enabled marker and sustains the
failure loop.

## Safety

The default path is designed to be idempotent and uses Google's official host
binary and LaunchAgent. If the wrapper fallback is requested, the script backs
up the original Google LaunchAgent at:

```text
/Library/LaunchAgents/org.chromium.chromoting.plist.google-original-codex
```

The wrapper runs the official Google host binary and restarts it if it exits.
It is no longer installed by default because it can mask the disabled Google
LLC background item instead of fixing the actual setting.

Logs are written to:

```text
/tmp/org.chromium.chromoting.wrapper.log
/tmp/org.chromium.chromoting.launchd.out.log
/tmp/org.chromium.chromoting.launchd.err.log
```

## Bug Notes For Google

Chromium issue:

<https://issues.chromium.org/issues/522541850>

Confirmed behavior:

- With Google LLC background activity off, macOS removes the official
  LaunchAgent after launch and the web UI shows setup/not registered.
- Turning Google LLC on allows the official agent to remain running without a
  wrapper or reinstall.
- The official process stayed on the same PID with no exits, restarts, or
  `HOST_DELETED` events during a 10-minute verification.

Observed versions:

- macOS 26.5.1
- Chrome Remote Desktop Host 149.0.7827.18

## License

MIT
