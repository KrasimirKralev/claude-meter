# Claude Meter

**A small desktop widget that shows how much Claude usage you have left, for every Claude Code
account on your computer at once.**

For people who use [Claude Code](https://claude.com/claude-code) and want to see their limits
without opening a terminal, especially with more than one subscription.

[![build](https://github.com/KrasimirKralev/claude-meter/actions/workflows/build-mac.yml/badge.svg)](https://github.com/KrasimirKralev/claude-meter/actions/workflows/build-mac.yml)
[![latest release](https://img.shields.io/github/v/release/KrasimirKralev/claude-meter)](https://github.com/KrasimirKralev/claude-meter/releases/latest)
[![license: MIT](https://img.shields.io/github/license/KrasimirKralev/claude-meter)](LICENSE)

<p align="center">
  <img src="assets/screenshot-widget.png" alt="The Claude Meter widget: four example accounts with their weekly usage and refill times, and a line saying which has the most room" width="480">
</p>

> **Unofficial; not affiliated with Anthropic.** Claude Meter reads the login Claude Code already
> keeps on your machine.

## What it does for you

- **Every account in one list**, with a line saying which has the most room and what refills next.
- **All the limits the server reports:** session, weekly and per-model, with refill times, extra
  usage and history.
- **Alerts** at the levels you choose.
- **One key away.** `Ctrl+\` shows and hides it; it also lives in the tray (menu bar on macOS).
- **Moves your sessions** to another account with a click, when [clx](#clx-move-a-running-session-to-another-account-linux) is installed (Linux).
- **A small planner beside it:** calendar, tasks, notes, habits, relax breaks and
  [bubble maps](#more-than-a-meter).

## Install

Downloads are on the [latest release](https://github.com/KrasimirKralev/claude-meter/releases/latest) page.

### Linux (x86-64)

Download `Claude.Meter-<version>.AppImage`, then:

```bash
chmod +x Claude.Meter-*.AppImage
./Claude.Meter-*.AppImage
```

- If it stops with `The SUID sandbox helper binary was found, but is not configured correctly`
  (Ubuntu 23.10 and later), add `--no-sandbox`. That switches off Chromium's process sandbox.
- An AppImage may need the FUSE 2 library (`libfuse2`, or `libfuse2t64` on Ubuntu 24.04 and later).

### macOS (Apple Silicon and Intel)

> **Read this first.** Claude Code on macOS normally keeps its login in the Keychain. Claude Meter
> reads only the `.credentials.json` file, not the Keychain, so on a Mac without that file it shows
> no usage.

Download `Claude.Meter-<version>-arm64.dmg` (Apple Silicon) or `-x64.dmg` (Intel) and drag
**Claude Meter** into **Applications**. The build is unsigned, so macOS blocks the first start:

1. Open the app once and close the warning.
2. **System Settings → Privacy & Security**, scroll down, press **Open Anyway**.

If macOS says the app "is damaged", run `xattr -cr "/Applications/Claude Meter.app"` and open it again.

### Windows

Untested, and no installer is published. You can try it [from source](#build-from-source).

## First use

1. Log in to Claude Code once (`claude`), if you haven't.
2. Start Claude Meter. It starts hidden: click its tray icon or press `Ctrl+\`.
3. Without a login it says **Connect to Claude**; with one, your usage appears.

To add another account, log it into its own directory. The meter picks it up within a minute:

```bash
CLAUDE_CONFIG_DIR=~/.claude-work claude auth login
```

On Wayland an app cannot grab a global hotkey. Add a custom keyboard shortcut in your desktop's
settings that starts Claude Meter again: a second start shows or hides the running one.

## Screenshots

| Dashboard | Plan |
|:---:|:---:|
| ![Dashboard with a table of four example accounts, a refill timeline and this week's usage against an even pace](assets/screenshot-dashboard.png) | ![Plan view: a month calendar beside the day's events](assets/screenshot-plan.png) |
| Every account in one table, when room comes back, and this week against an even pace. | The calendar's month beside the day, with tasks, habits and notes one tab away. |

| Maps | Notes |
|:---:|:---:|
| ![A finished bubble map on a dotted canvas](assets/screenshot-maps.png) | ![A board of coloured notes](assets/screenshot-notes.png) |
| Sketch freely, press Digitize, and get a finished map. | A board of notes with a Markdown editor. |

## How it works

The app looks for `~/.claude/.credentials.json` and `~/.claude-*/.credentials.json`, the files Claude
Code keeps its logins in. Every few minutes it asks Anthropic's usage endpoint about each account.
When a token is close to expiring it refreshes it with Anthropic and **writes the new token back to
the same file**. It has no API key of its own.

What goes over the network:

- Anthropic: usage and token refresh. Your Claude Code token goes nowhere else.
- `status.claude.com`, to show outages.
- GitHub, to look for a new release of the app.
- Google, only if you connect a calendar, and Claude, only when you press **Digitize** in Maps.

## Requirements and limits

- Claude Code installed and logged in, with a Claude subscription.
- On macOS, the Keychain limit [above](#macos-apple-silicon-and-intel).
- The Linux AppImage is built by hand and attached to releases; CI builds only the macOS files.
- Where the sandbox flag is needed, the menu entry and start-at-login that the app writes do not
  pass it yet.
- **Relax breaks are on by default:** full-screen scenes with music at 11:00, 13:00, 15:00 and 17:00,
  with a heads-up you can put off or skip. To turn them off, put `{ "enabled": false }` in
  `~/.claude/usage-widget-relax.json`.
- The usage endpoint is not a documented public API and can change.

## More than a meter

- **Maps.** A dotted canvas in the dashboard. Draw with mouse, pen or touch, press **Digitize**, and
  Claude proposes a bubble map that you accept piece by piece. It uses the account with the most room.
  See [`maps/`](maps/).
- **Calendar.** Local and repeating events, reminders, a Join button for Meet, Zoom or Teams links,
  and optional read-only Google Calendar sync.
- **Tasks.** Type "Call Sam tomorrow 3pm" and it becomes a task with a calendar event. `Ctrl+]` adds
  one from anywhere.
- **Notes.** A board of Markdown notes with tags, search and tables; export to Markdown or PDF.
- **Habits.** Training, reading and relax, a month at a time, with streaks.
- **Themes.** Brutal, Karchx, Light, Dark, Nord and Dracula.

## clx: move a running session to another account (Linux)

[`clx`](clx/) starts Claude Code on whichever account has the most room. When that account reaches
its limit mid-task, clx moves the **same running session** to the next one. With clx installed, the
meter's **Active** badge follows your sessions, and a click on an account moves every session there.

```bash
curl -fsSL https://github.com/KrasimirKralev/clx/releases/latest/download/clx.tar.gz | tar xz
./clx/install.sh
```

How it works, its limits and Anthropic's terms: [KrasimirKralev/clx](https://github.com/KrasimirKralev/clx).
The meter works without it.

## Settings

Change theme, hotkey, alert levels and accounts in the dashboard. They are stored in
`~/.claude/usage-widget-settings.json`; if a data file is damaged, the app sets it aside as
`<name>.bad-<time>` instead of overwriting it.

<details>
<summary>Google Calendar setup (optional, needs your own Google OAuth client)</summary>

Calendar sync is off until you add a client; the app ships with none.

1. In the [Google Cloud Console](https://console.cloud.google.com/), create or select a project.
2. **APIs & Services → Enable APIs**: enable the **Google Calendar API**.
3. **Credentials → Create Credentials → OAuth client ID**, type **Desktop app**. Copy the ID and secret.
4. Under **OAuth consent screen**, add yourself as a **Test user**.
5. Put them in `~/.claude/usage-widget-google.json`
   ([example](usage-widget-google.example.json)), or set `GCAL_CLIENT_ID` and `GCAL_CLIENT_SECRET`
   before starting the app:

   ```json
   { "client_id": "YOUR_ID.apps.googleusercontent.com", "client_secret": "YOUR_SECRET" }
   ```

6. Restart, open **Settings**, click **Add a Google account**.

The sign-in returns to `http://127.0.0.1:48271/callback` on your own machine. The scope is
`calendar.readonly`.

</details>

## Build from source

```bash
git clone https://github.com/KrasimirKralev/claude-meter && cd claude-meter
npm install
npm run bundle:maps    # builds maps/ once (needs Node 24); without it there is no Maps section
npm start
npm test               # the app's tests
npm run test:maps:install && npm run test:maps   # Maps' tests
```

`npm run build:mac` makes the DMGs (on macOS only; CI does it on every push to `main` that changes
more than docs). `npm run build:linux` makes the AppImage. `npm run build:win` is defined but untested.

Built with Electron and vanilla JavaScript; Maps is React with Vite.

## Contributing

Bug reports and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Thanks to
[@GeorgiK77](https://github.com/GeorgiK77) for the quick-task global shortcut.

If Claude Meter is useful to you, a star helps other people find it.

More from [@KrasimirKralev](https://github.com/KrasimirKralev): [Harvest Hollow](https://github.com/KrasimirKralev/harvest-hollow),
a 3D farming game for two that runs in the browser.

## License

[MIT](LICENSE)
