<div align="center">

<img src="logo.png" alt="Privoo Browser" width="96" />

# Privoo Desktop Browser

**A fast, private browser that works for you, not for advertisers.**

Ads and trackers blocked out of the box. No accounts, no sync servers, no telemetry.
Everything you do stays on your device.

[![License](https://img.shields.io/badge/license-MIT-57a97e)](LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-57a97e)](https://discord.gg/WweUzF3YCQ)

</div>

---

## What's new in 6.0.8

The ghost is back, and the browser stopped talking to people you never asked it to.

- **The original logo is restored.** `logo.png`, `logo.ico` (seven sizes) and
  `logo.icns` are the old ghost artwork again, exactly as they were before the
  generated shield icon.
- **No third-party favicon lookups.** History, bookmarks, the new tab page, the
  sidebar, the bookmarks bar, the tab strip, the saved-password list and the
  command palette each fetched site icons from Google's `s2/favicons` or
  DuckDuckGo's `ip3` — which handed a third party the hostname of every site you
  had visited, bookmarked or saved a password for, permanently, with no setting
  to stop it. Those requests are gone. Pages still supply their own icons;
  everything else falls back to a local glyph.
- **Search suggestions are opt-in and stay out of private windows.** They were
  on by default, fired a few milliseconds after each keystroke, and asked the
  search engine for the text before Enter was pressed. They now default off, the
  new tab page honours the same switch, and a private window never sends them.
- **Suggestions go through the proxy.** The request used Node's `fetch`, which
  ignores both the proxy and Chromium's resolver, so in Tor mode typing still
  left over the real IP after a plaintext DNS lookup. It uses `net.fetch` now,
  and the dead `weather-snippet` handler that had the same problem is gone.
- **A saved password needs a real gesture.** The autofill script asked for the
  credential at document load, so any site with a saved login had the password
  written into its own DOM without a single interaction. It now asks once, on
  the first click or focus inside the login form, and the guest bridge forwards
  only the three autofill channels — it used to forward whatever channel name a
  page asked for, including ones that drive browser UI.
- **Private windows leave no record.** Downloads started privately were written
  into the shared `downloads.json`; Discord Rich Presence published private tab
  titles and hostnames; the save-password bar could store a private login. All
  three are gated now.
- **Clear-on-exit clears the tab session.** It never did, and the renderer wrote
  the open-tab list back to disk on `pagehide`, right after the wipe.
- **Third-party cookies stay blocked across site families.** The OAuth/SSO
  exemption matched the request host on its own, so any page anywhere could
  embed Facebook, TikTok or X and keep their tracking cookies. It applies only
  within one family now, and the Cloudflare analytics host is off the list.
- **WebRTC stops leaking the real address behind a proxy**
  (`disable_non_proxied_udp`), camera and mic requests are refused for
  cross-origin iframes, and clipboard-read, screen capture, local fonts,
  sensors, HID/serial/USB and `unknown` permissions are denied instead of
  silently granted — there is no prompt UI behind them to say yes to.
- **yt-dlp and the blocklist downloader use the proxy** instead of connecting
  straight out from the real IP.

## What's new in 6.0.6

A hardening and polish release.

- **One permission policy.** The synchronous permission check used to answer
  "granted" for everything, so a page could probe geolocation, notifications,
  MIDI, HID, serial and USB even when the prompt path would have denied them.
  Both paths now go through the same decision, and idle detection and
  `openExternal` are denied outright.
- **External links are filtered.** A page can no longer hand an arbitrary URL
  to `shell.openExternal`; only `http`, `https`, `mailto` and `tel` leave the
  browser, and anything else is refused and logged.
- **A CSP on every `privoo://` page.** Injected markup can no longer pull a
  remote script into a privileged internal page, and remote frames cannot be
  used to reach a privileged origin.
- **Renaming a profile keeps its avatar.** A name-only edit to the built-in
  profile used to blank its avatar; `undefined` now means "not part of this
  edit".
- **One default, not two.** The new-tab clock was declared twice in the
  settings defaults, so the later, stale one silently won.
- **A finish pass on the chrome and on its own pages**: softer elevation,
  larger corner geometry, popovers that rise into place, hover-only tab
  affordances, a focused address bar that lifts by one step, and matching
  scrollbars and selection colours everywhere.

---

## Why Privoo

Most browsers monetise your attention. Privoo doesn't. It ships with a serious
content blocker enabled by default, hardens your fingerprint, and keeps every
byte of your browsing data local. There is no account to create and nothing to
opt out of.

- **Private by default** — you shouldn't have to configure privacy; it's on from the first tab.
- **Genuinely fast** — blocking ads and trackers at the network layer means pages load less junk.
- **Yours to shape** — accent colours, layouts, themes, and a set of first-party extensions.

---

## Features

### Privacy & Security

| Feature | What it does |
| --- | --- |
| **Ad & Tracker Blocking** | EasyList, EasyPrivacy and uBlock Origin lists, enforced at the network layer |
| **Custom Filter Lists** | Add your own list URLs, or disable any built-in default (Settings → Privacy) |
| **HTTPS-Only Mode** | Automatically upgrades insecure `http://` connections |
| **Third-Party Cookie Blocking** | Stops cross-site tracking cookies |
| **DNS-over-HTTPS** | Encrypted DNS via Cloudflare, AdGuard, Quad9, NextDNS, Google or a custom resolver |
| **Fingerprint Protection** | Canvas noise (deterministic per-origin), User-Agent normalisation, WebRTC IP-leak protection |
| **Do Not Track & Global Privacy Control** | Sends both privacy signals with requests |
| **Paste Protection** | Checks a link you paste into the address bar for the tricks that make an address read as one site while pointing at another — a name hidden before an `@`, characters that only look like letters, a well-known brand on somebody else's domain |
| **Pop-up Blocking** | A page may only open a window if you just interacted with it. Links, sign-in popups and downloads all follow a click, so they still work; pop-unders and timed ad redirects do not |
| **Tracking-Param Stripping** | Removes `utm_*`, `fbclid`, `gclid` and friends; minimises the `Referer` header |
| **Proxy & Tor** | Route traffic through a manual proxy or a bundled Tor circuit |
| **Profiles & Guest Mode** | Fully isolated browsing identities, plus a no-history guest session |
| **Family Filtering** | Optional adult-content blocking at the DNS and navigation layers |
| **Password Vault** | Encrypted, local-only credential storage with autofill |

### Built-in Extensions

First-party tools that live on the **Extensions** page — no installing, no third parties.

| Extension | Default | What it adds |
| --- | --- | --- |
| **Privacy Shield** | Always on | Ad, tracker and malware blocking |
| **Downloads** | Always on | Download manager in the toolbar |
| **HTTPS-Only Mode** | On | Automatic secure-connection upgrades |
| **Password Vault** | On | Encrypted local logins + autofill |
| **Privoo AI** | On | AI assistant with saved chat history |
| **Notes** | Off | A quick scratchpad in your toolbar |
| **Calculator** | Off | A full calculator in your toolbar |
| **Media Downloader** | Off | Save video/audio from pages (yt-dlp) |
| **Lucid Mode** | Off | Hover any video for a star + slider that lifts clarity, colour and depth |

Third-party `.crx` / unpacked extensions can also be loaded from the same page.

### Browsing

- **Tabs** — drag-to-reorder, tab groups, and Chrome-style shrink-to-fit sizing
- **Tab previews** — rest on a tab to see a thumbnail of that page underneath it, for when nine tabs on one site all have the same title
- **Tab reactions** — pin an emoji to a tab so one of twenty identical tabs is findable at a glance
- **Tab islands** — tabs from the same site group themselves visually, without becoming a formal tab group
- **Vertical Tabs** — collapsible side panel, icon rail, integrated toolbar, Spotlight-style search
- **Split View** — two pages side by side; drag a tab onto either half of the page to split instantly
- **Privoo AI** — inline panel or full window, backed by *your* key (Anthropic, OpenAI, Gemini, DeepSeek, or a local Ollama model), with a chat-history sidebar
- **Reader, Focus & Mobile View** — strip the clutter, hide the chrome, or emulate a phone
- **Picture-in-Picture & Media Controls** — pop out video, control playback from the toolbar
- **Command Palette** — `Ctrl + K` for everything
- **History, Bookmarks & Downloads** — searchable, local, yours

### New Tab

- Clean search bar with live suggestions and your engine's icon
- Optional shortcut tiles, live clock, weather, and privacy stats
- **Random wallpaper** — a different freely licensed photograph behind every new
  tab, credited to its photographer in the corner. A batch is fetched once an
  hour and shared across tabs, so ten new tabs is one download. Off by default;
  a fresh new tab is a plain surface until you turn it on or pick your own image
- Optional **Privoo News** link — release notes rendered locally, never fetched

### Customisation

- **Dark mode** — a comfortable neutral grey, not pure black: the tab strip,
  toolbar, panels and page area each sit on their own step of one scale, so the
  window reads as a frame around a page instead of a single flat slab
- **Accent colour** — recolours the entire interface, including page favicons.
  The default *Mono* accent is adaptive: white on the dark UI, ink on the light one
- **Wallpapers** — Settings → Appearance → Wallpaper. Random photos, or your own
  image or looping video. "Stretch over the whole browser" runs it behind the
  tab strip and toolbar too, which then go frosted glass over it
- **Themes** — light/dark, transparency & glassmorphism (Mica/Acrylic on Windows, vibrancy on macOS).
  Preset themes are drawn from their own palettes as gradients, so there is no
  image set to download, ship, or fail to load
- **Your Vibe** — an ambient hue gradient washed across the UI
- **Layout** — interface font, corner style, compact mode, font scaling, custom CSS
- **Search engines** — Google, Bing, DuckDuckGo, Brave, Startpage, Ecosia, Qwant, Yandex, Kagi, or custom
- **Discord Rich Presence** with optional theme sync

---

## Installation

**Requirements:** Node.js 16+ and npm.

```bash
npm install      # install dependencies
npm start        # run in development
npm run dist     # build a production installer
```

Prebuilt installers are available on the [Releases](https://github.com/sharp4real/privoobrowser/releases) page. Privoo auto-updates itself.

---

## Keyboard Shortcuts

**Tabs**
`Ctrl+T` new · `Ctrl+W` close · `Ctrl+Shift+T` reopen · `Ctrl+Tab` next · `Ctrl+1–8` jump · `Ctrl+9` last · `Ctrl+Shift+A` search tabs

**Navigation**
`Ctrl+L` address bar · `Ctrl+R` / `F5` reload · `Alt+←` back · `Alt+→` forward

**Features**
`Ctrl+K` command palette · `Ctrl+H` history · `Ctrl+J` downloads · `Ctrl+N` new window · `Ctrl+Shift+N` incognito · `Ctrl+Shift+E` split view · `Ctrl+Shift+R` reader · `Ctrl+Shift+F` focus mode · `F12` dev tools

**Zoom**
`Ctrl +` in · `Ctrl -` out · `Ctrl+0` reset

---

## Architecture

```
privoo/
├── main.js                 # Main process — windows, IPC, ad blocking, privoo:// protocol
├── preload.js              # IPC bridge → window.privoo
├── webview-preload.js      # Internal-page bridge → window.privooInternal
├── settings-store.js       # Settings defaults + persistence
├── profile-store.js        # Browser profiles
├── session-store.js        # Tab session save/restore
├── history-store.js        # History database
├── download-store.js       # Download tracking
├── password-store.js       # Encrypted password vault
├── ai.js                   # Privoo AI backend (provider proxy + key encryption)
├── ai-files.js             # Local text extraction for AI attachments
├── ai-ocr.js               # Local OCR for image attachments
├── ytdlp.js                # Media download engine
├── blocklist.js            # Built-in fallback host blocklist
├── privoo-protection.js    # Malware / phishing navigation checks
├── extension-*.js          # Third-party extension host, shims and compat layer
└── renderer/
    ├── index.html          # Browser UI shell
    ├── renderer.js         # Tabs, toolbar, panels, injections
    ├── styles.css          # Interface styles — palette + component structure
    ├── theme.css           # Finish pass over styles.css (shape, spacing, motion)
    └── internal/           # privoo:// pages
        ├── page-theme.css  # Shared palette for every internal page
        ├── newtab.html     · settings.html   · ai.html
        ├── news.html       · downloads.html  · history.html
        ├── bookmarks.html  · extensions.html · incognito.html
```

**Built on:** Electron · Chromium · [`@ghostery/adblocker-electron`](https://github.com/ghostery/adblocker)

---

## Configuration

Settings live at:

| Platform | Path |
| --- | --- |
| Windows | `%APPDATA%/privoo/privoo-settings.json` |
| macOS | `~/Library/Application Support/privoo/privoo-settings.json` |
| Linux | `~/.config/privoo/privoo-settings.json` |

Selected defaults:

```json
{
  "searchEngine": "google",
  "adBlocking": true,
  "httpsUpgrade": true,
  "blockThirdPartyCookies": true,
  "dnsOverHttps": true,
  "dohProvider": "cloudflare",
  "canvasSpoofing": true,
  "webrtcProtection": true,
  "doNotTrack": true,
  "pasteProtection": true,
  "popupBlocking": true,
  "tabHoverPreview": true,
  "accentColor": "#ffffff",
  "darkMode": true,
  "autoUpdates": true
}
```

`"accentColor": "#ffffff"` is the adaptive **Mono** accent rather than literal
white — it resolves to white on the dark interface and to ink on the light one.
Any other hex is used as given.

---

## Troubleshooting

**Ad blocking doesn't seem active** — restart Privoo (filter lists are compiled at launch) and confirm it's enabled in `privoo://extensions/`.

**Video won't play / black frame** — try disabling hardware acceleration in Settings → Performance. Privoo already works around the common GPU cold-start case automatically.

**Downloads not appearing** — check the download folder in Settings and that Privoo has write permission; `privoo://downloads/` shows live status.

---

---

## License & Credits

MIT — see [LICENSE](LICENSE).

Built with **Electron** and **Chromium**. Blocking powered by **Ghostery's** adblocker engine and the **EasyList** / **uBlock Origin** filter lists.

## Support

- **Discord** — [join the community](https://discord.gg/WweUzF3YCQ)
- **Issues** — [GitHub Issues](https://github.com/sharp4real/privoobrowser/issues)
- **Discussions** — [GitHub Discussions](https://github.com/sharp4real/privoobrowser/discussions)

---

## Roadmap

- [x] Multiple profiles + Guest mode
- [x] Vertical tabs & Split view
- [x] Built-in AI assistant with chat history
- [x] Custom filter lists
- [x] First-party built-in extensions (Notes, Calculator, Lucid Mode…)
- [ ] Full third-party extension (CRX) support

---

<div align="center">

**Privoo is an independent project. No telemetry. No tracking. No data collection.**

</div>
