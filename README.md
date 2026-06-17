# Kindle AI Chat

A single-file AI chat client for the **Amazon Kindle Paperwhite 2 (6th gen)** running firmware **5.12.2.2**.

No server. No build step. No dependencies. One `.html` file — copy it to your Kindle and open it.

![Kindle Paperwhite 2](https://img.shields.io/badge/Kindle-Paperwhite%202%20%286th%20gen%29-lightgrey?style=flat-square)
![Firmware](https://img.shields.io/badge/Firmware-5.12.2.2-lightgrey?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-blue?style=flat-square)

---

## What it does

- Connects to [OpenRouter](https://openrouter.ai) — a single API that gives access to 100+ AI models
- Fetches and lists all **free models** from OpenRouter live at runtime, filtered by `pricing.prompt == 0`
- Runs a **continuous multi-turn chat** — full conversation history is sent with every request
- Saves your API key, model choice, font settings, and unsent draft in `localStorage`
- UI designed for e-ink: light colours only, no dark fills, high contrast text, large tap targets
- Built entirely in **ES5 JavaScript** and plain CSS — compatible with the Kindle's old WebKit browser

---

## Requirements

- Amazon Kindle Paperwhite 2 (6th gen, 2013), firmware 5.12.2.2
  — also compatible with Kindle 7th gen on the same firmware line
- Wi-Fi connection on the Kindle (for API requests)
- A free [OpenRouter account](https://openrouter.ai) and API key

---

## Installation

1. Connect your Kindle to your PC via USB
2. The Kindle appears as a drive in File Explorer (Windows) or Finder (macOS)
3. Create a folder called `html` at the root of the Kindle drive
4. Copy `index.html` into that folder
5. Disconnect USB
6. On the Kindle: tap **Menu (⋮) → Experimental Browser**
7. Type this URL in the address bar and bookmark it:

```
file:///mnt/us/html/index.html
```

---

## First use

1. Tap **Settings** to open the settings panel
2. Enter your OpenRouter API key (`sk-or-...`) and check **Remember key**
3. Tap **Load Free Models** — the dropdown fills with all currently free models
4. Pick a model, adjust font family and size if needed
5. Tap **Save** — the panel closes
6. Type a message and tap **Send**

Get a free API key at: [openrouter.ai/keys](https://openrouter.ai/keys)

---

## Features

| Feature              | Details                                                                                                      |
|----------------------|--------------------------------------------------------------------------------------------------------------|
| Provider             | [OpenRouter](https://openrouter.ai)                                                                          |
| Free model detection | Live-fetched from `/api/v1/models`, filtered by zero-cost pricing                                            |
| Multi-turn chat      | Full conversation history sent on every request                                                              |
| Font selector        | Amazon Ember, Baskerville, Bookerly, Caecilia, Caecilia Condensed, Futura, Helvetica, OpenDyslexic, Palatino |
| Default font         | Bookerly (Kindle's default reading font)                                                                     |
| Font size            | Slider 15–36px, default 22px                                                                                 |
| Persistent settings  | API key, font, model, system prompt saved in `localStorage`                                                  |
| Draft restore        | Unsent message restored on reload                                                                            |
| Stop button          | Aborts in-flight XHR request                                                                                 |
| Timeout              | 60-second request timeout with user feedback                                                                 |
| Error handling       | Per-status messages for 400, 401, 402, 429, 5xx                                                              |

---

## Kindle browser compatibility

The Kindle Paperwhite 2 (6th gen) firmware 5.12.2.2 browser is WebKit 531/534 (Safari 4/5 era, circa 2009).
This file is written specifically to work within its constraints:

| Does not work                     | How it is handled                                            |
|-----------------------------------|--------------------------------------------------------------|
| `position: fixed / sticky`        | Status bar placed in normal document flow                    |
| Flexbox / grid                    | All layout uses `display: block` and `display: inline-block` |
| `<meta name="viewport">`          | Ignored — `body { width: 740px }` used instead               |
| `fetch()`                         | `XMLHttpRequest` used throughout                             |
| `const` / `let` / arrow functions | All `var` and `function() {}`                                |
| Touch / pointer events            | All interactivity via `onclick` only                         |
| `element.scrollTo()`              | `scrollIntoView()` used instead                              |

---

## Project structure

```
kindle-ai-chat/
├── index.html       # The entire application — HTML + CSS + JS in one file
├── README.md        # This file
├── CHANGELOG.md     # Version history
├── LICENSE          # MIT license
└── .gitignore       # Standard ignores
```

The app is intentionally a single file because the Kindle browser opens `file://` URLs directly.
Keeping everything in one file means no path issues and nothing to forget when copying to the device.

---

## API

This app uses the [OpenRouter API](https://openrouter.ai/docs):

| Endpoint                        | Purpose                                       |
|---------------------------------|-----------------------------------------------|
| `GET /api/v1/models`            | Fetch all available models                    |
| `POST /api/v1/chat/completions` | Send chat messages (OpenAI-compatible format) |

Your API key is stored only in `localStorage` on your Kindle. It is never sent anywhere except directly to
`openrouter.ai`.

---

## License

MIT — see [LICENSE](LICENSE)