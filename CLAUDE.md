# SyncTube — Project CLAUDE.md

A standalone project. It has nothing to do with FleetPulse, ParcelHub, VisitFlow or any
other repo on this machine — do not pull context, conventions or stack choices from them.

---

## What this is

A watch-party page: two or more people open the same room code and watch/listen to the
same YouTube video in sync, with chat, a queue, and autoplay.

- Repo: https://github.com/dataanalyst1029/synctube (public, branch `main`)
- Live: https://dataanalyst1029.github.io/synctube/ (GitHub Pages, serves `main` root)
- Local: `C:\Users\ASUS\watchparty`

---

## Stack

**One file, plus the PWA shell.** `index.html` holds all markup, CSS and JS. No build
step, no bundler, no framework, no package.json, no backend. Keep it that way.

The only other files are the ones a PWA cannot inline — `manifest.webmanifest`, `sw.js`
(a service worker must be its own same-origin script) and `icons/`. Do not grow this set;
anything new still belongs inside `index.html`.

All paths in the manifest, the registration and the icon links are **relative** (`./`),
because Pages serves the app from `/synctube/`, not from a domain root.

External dependencies, loaded from CDN at runtime:

| What | Source |
|---|---|
| YouTube IFrame Player API | `https://www.youtube.com/iframe_api` |
| mqtt.js 5.10.1 | unpkg, with a jsdelivr fallback |

---

## How sync works

There is no server. Clients talk over a **public MQTT broker** on WebSocket
(`broker.emqx.io:8084`, falling back to hivemq and test.mosquitto).

Topics: `synctube/v1/<ROOM>/{state,presence,chat,req,pong}`

One client is the **host** and is authoritative. It publishes the full state to the
`state` topic **retained** (so late joiners get it immediately) every 2.5s:

```
{ rev, host, hostName, videoId, title, channel, playing, position, at,
  queue, everyone, autoplay, upnext, upnextAt, hostSince, hostLeft }
```

Guests compute a target time from `position` + elapsed and seek when drift exceeds
tolerance. Because `at` is the host's wall clock, guests correct for it with an
**NTP-style ping/pong** on the `req`/`pong` topics (`offset = hostStamp + rtt/2 - now`,
lowest-RTT sample wins). Do not go back to the naive `at - now` estimator — it bakes in
one-way latency and put guests ~250ms behind.

**Host succession:** a weak connection must never move the host role. Handover happens
only when the host explicitly leaves (a `bye`, or `hostLeft` in state), or when a room
has had no host at all past a grace period, or when the host presses *Make host* on
someone. After long host silence, guests are offered a manual claim button — never an
automatic transfer.

---

## Things that are deliberate

- Room codes are semi-private; the broker is public, so chat is not confidential. Said so
  in the README; don't claim otherwise in the UI.
- A YouTube Data API key is **optional** and lives only in the user's browser
  (`localStorage` key `st.ytKey`). It is never committed and never passed through chat.
  Without a key, search falls back to Piped/Invidious mirrors.
- Other `localStorage` keys: `st.name`, `st.hostRoom`, `st.mirror`.
- Autoplay picks the next track by searching the artist (derived from the channel name
  unless it looks like a record label), not from YouTube's related-videos feed — the
  mirrors' related endpoints were probed and are unusable.
- The error overlay stays up for videos whose owner disabled embedding; auto-skip only
  fires when there is somewhere to skip to.
- `sw.js` exists for installability, **not** for offline use — the app needs the broker
  and YouTube anyway. It fetches the document network-first so a `git push` still reaches
  every device on the next load. Never make it cache-first for the document.
- The service worker is registered immediately, not on `window.load`: `load` waits for
  the YouTube API script, which can be slow or blocked.
- **One device cannot drive two Bluetooth headsets from this app, ever.** Output routing
  is an OS capability (Android Audio Share / Auracast, Samsung Dual Audio, macOS
  Multi-Output Device), and no browser or app API exposes a second audio sink. The page
  additionally cannot touch its audio at all, since it lives in a cross-origin YouTube
  iframe — `setSinkId` is useless here. The answer to "two listeners" is two devices in
  one room, which is the whole point of the app.

---

## Testing notes

- `python -m http.server 8787 --directory C:\Users\ASUS\watchparty`, then open two tabs.
- Two tabs on the same origin **share one localStorage** — per-client storage differences
  cannot be tested that way.
- Deploy is just `git push`; Pages picks it up. Tell the user to hard-refresh every device.

---

## Current focus

Feature-complete and deployed. No open work.
