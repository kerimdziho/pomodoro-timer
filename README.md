# Pomodoro Timer

A distraction-free Pomodoro and custom study-loop timer. Build your own sequence of focus and break blocks of any length, from 25-minute sprints to multi-hour study sessions, and let it run on a loop.

**[▶ Open the live timer](https://kerimdziho.github.io/pomodoro-timer/)**

The whole app is a single `index.html` file: no build step, no dependencies, no server.

![Pomodoro Timer screenshot](docs/screenshot.png)

## Features

**Custom sequences**
- Add, rename, reorder (drag or ▲▼), duplicate and delete blocks
- Set each block's length in hours, minutes and seconds
- Mark each block as Focus or Break
- Loop the entire sequence, or stop after the last block
- Optionally auto-start the next block
- Presets: Classic 25/5, Long Study Loop (2h / 10m / 1h 30m / 10m) and 50/10

**Alarm**
- Built-in chime generated with the Web Audio API, so no sound files are needed
- Upload your own ringtone (MP3, WAV, OGG…). It's stored in the browser, so it stays after you reload
- Volume slider and a Test Sound button
- Play the alarm once, or loop it until you click **Dismiss / Next Block**

**Timer**
- Large `HH:MM:SS` countdown with a circular progress ring
- Shows the current block, what's up next, the time left in the sequence and when it will end
- Controls: Start/Pause, Reset Block, Skip, Reset Entire Loop
- Live tab title, e.g. `01:45:20 - Deep Work`
- Desktop notifications when a block finishes

**Reliability**
- Timing uses `Date.now()` timestamps instead of counting `setInterval` ticks, so it doesn't drift in background tabs
- If the device sleeps through several blocks, the timer catches up to where it should be
- Your sequence, settings and a timer in progress are saved to `localStorage`

**Design**
- Dark UI that shifts between focus colours (amber or indigo) and break colours (teal or sage)
- Responsive down to phone width, and respects `prefers-reduced-motion`

## Usage

### Run locally
Download or clone the repo and open `index.html` in any modern browser.

```bash
git clone https://github.com/kerimdziho/pomodoro-timer.git
cd pomodoro-timer
open index.html        # macOS. Use xdg-open on Linux or start on Windows
```

> Browsers only allow sound and notifications after you interact with the page. Press **Start** (or **Enable notifications**) once and both will work.
> Notifications need a secure context. They work on GitHub Pages (HTTPS) and `localhost`, but some browsers block them on `file://` pages.

### Host on GitHub Pages
This repo includes a workflow (`.github/workflows/pages.yml`) that publishes the site on every push to `main`.

1. Push the repo to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. After the workflow finishes, the timer is live at `https://kerimdziho.github.io/pomodoro-timer/`.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Start / pause (or dismiss the alarm) |
| <kbd>N</kbd> | Skip to the next block |
| <kbd>R</kbd> | Reset the current block |
| <kbd>Esc</kbd> | Dismiss the alarm |

## How it works

- **Timing:** when a block starts, the app stores its end time (`endAt = Date.now() + remaining`). Each tick recomputes `endAt - Date.now()`, so throttled timers in background tabs can't cause drift. When one block ends, the next one's end time is chained from the previous `endAt`, so no seconds are lost between blocks.
- **Storage:** the sequence and settings go in `localStorage` under `studyLoopTimer.v1`. A custom ringtone can be too large for `localStorage`, so it's kept in IndexedDB.
- **Chime:** the chime is a four-note bell arpeggio. Each note is a sine fundamental plus a few quiet overtones with an exponential decay.

## Browser support

Works in current Chrome, Edge, Firefox and Safari. Desktop notifications depend on browser and OS settings. Some mobile browsers don't support page notifications.

## License

[MIT](LICENSE) © kerimdziho

**Live demo:** https://kerimdziho.github.io/pomodoro-timer/
