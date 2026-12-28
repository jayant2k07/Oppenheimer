# OppenHeimer

A minimal, dark, multi-model AI chat console that runs in your browser, powered by [OpenRouter](https://openrouter.ai). Built with plain HTML, CSS and JavaScript: no framework, no build step, no backend.

![OppenHeimer home screen](docs/screenshot.png)

## Features

- **Switch models** from a menu, or type any OpenRouter model ID
- **Conversation history** in a sidebar, with delete
- **Bring your own key**, optionally remembered in your browser
- **Installable** as a Progressive Web App (PWA)
- **Offline app shell** through a service worker (chatting still needs internet)

## Tech stack

| Part | Used |
|---|---|
| UI | HTML5, CSS3, vanilla JavaScript |
| AI API | OpenRouter Chat Completions |
| Storage | `localStorage` |
| PWA | Web App Manifest, Service Worker |
| Local server | Python `http.server` |

## Getting started

You need Python 3 and a modern browser.

```bash
git clone https://github.com/YOUR_USERNAME/oppenheimer-app.git
cd oppenheimer-app
```

| OS | Command |
|---|---|
| macOS / Linux | `bash start.sh` |
| Windows | double-click `start.bat` |

Then open <http://localhost:8744> (it usually opens by itself).

### Add your API key

1. Create a key at [openrouter.ai/keys](https://openrouter.ai/keys).
2. Click **key** at the top right, paste it and click **Save**.

The default model, Nemotron 3 Ultra, is a free endpoint with rate limits. Paid models need OpenRouter credit.

### Install as an app

- **Chrome / Edge:** install icon in the address bar
- **Safari (macOS):** File → Add to Dock
- **Android / iOS:** browser menu → Add to Home Screen

## Project structure

```
oppenheimer-app/
├── index.html       # UI, styles and app logic
├── sw.js            # service worker (caches the app shell)
├── manifest.json    # PWA metadata
├── start.sh         # launcher for macOS / Linux
├── start.bat        # launcher for Windows
├── favicon.ico
├── icon-*.png       # app icons
└── docs/            # screenshot
```

## Privacy

There is no server of its own. Conversations, and your key if you choose to remember it, are kept in this browser's `localStorage`. Messages and your key are sent to OpenRouter, which passes messages to the model provider. Free endpoints may log prompts, so do not send sensitive data.

History does not sync between devices.

## Limitations and roadmap

- [ ] Streaming responses
- [ ] Markdown and code block rendering
- [ ] Export and import of conversations
- [ ] Stop and retry buttons

## License

[MIT](LICENSE)
