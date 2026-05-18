Here's a README for the **ChartSight** file:

---

# ChartSight — AI Crypto Chart Analyzer

A single-file HTML web app that lets users upload a crypto trading chart screenshot and receive a full AI-powered technical analysis via the Claude Vision API.

## What it does

- **Upload any chart image** (PNG, JPG, WEBP, GIF, BMP, up to 20MB) via drag-and-drop or file picker
- **Optional context inputs**: trading pair, timeframe, exchange, and a specific question to focus the analysis
- **Sends the image to Claude** (`claude-sonnet-4-20250514`) with a structured prompt requesting JSON output
- **Renders a full analysis dashboard** including:
  - Overall verdict (BULLISH / BEARISH / NEUTRAL) with confidence bar
  - Pattern detection, trend structure, and momentum reading
  - Key price levels (resistance, support, targets, stop losses)
  - Bull and bear scenarios with probabilities
  - Concrete trade signals (entry, stop, target for LONG/SHORT setups)
  - A 4-step action plan with specific price levels
  - A dynamically generated SVG "signal sketch" showing key levels and bias arrow

## Tech stack

- **Vanilla HTML/CSS/JS** — no build step, no dependencies, single file
- **Anthropic Messages API** — `POST /v1/messages` with base64 image input
- **Google Fonts** — DM Mono + Syne
- Custom SVG chart sketch generated client-side from the AI's `sketchData` response

## How to run

Just open the HTML file in a browser — no server needed for the UI itself. The Anthropic API key must be injected at the network/proxy level (the fetch call has no `x-api-key` header in the code, so it expects the key to be handled externally, e.g. via a proxy or the Claude.ai artifact environment).

## Key design decisions

- **JSON-only prompt**: Claude is instructed to return raw JSON with no markdown, enabling direct `JSON.parse()` on the response
- **Truncation recovery**: The parser attempts to auto-close incomplete JSON objects if the response is cut off before `max_tokens` is reached
- **Disclaimer**: Results are framed as educational only, not financial advice
