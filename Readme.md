# LLM Playground

An interactive, single-page playground for sending prompts to Groq models directly from the browser.

## Features

- Chat-style prompt composer and conversation view
- Groq model discovery with a fallback model list
- Temperature, maximum output tokens, and stop-sequence controls
- Optional web-search and reasoning settings
- Streaming responses and request timing metrics
- API usage and token metrics when provided by Groq
- Generated `curl` and Python request examples
- Prompt analysis for few-shot/zero-shot techniques
- Local-only API key handling; optionally remember the key for the current browser tab session

## Run locally

This project has no build step or package dependencies.

1. Clone or download the repository.
2. Open `index.html` directly in a browser, or serve the directory with a local static server:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.
4. Enter a Groq API key, select a model, and run a prompt.

## Security

Requests are made directly from the browser to Groq. A browser-stored API key can be read by browser extensions or scripts running on the page, and direct browser use may expose the key to the device or network environment. Do not use a production or privileged key. If the key is remembered, the app stores it in `sessionStorage` for the tab session.

For shared or production use, proxy requests through a backend so secrets are not sent to browser clients.

## Repository

- `index.html` — application markup, styles, and JavaScript
- `Readme.md` — project documentation
