# Peekalong (working name)

An AI coach that looks at your screen while you work in creative apps (FL Studio, Photoshop, Blender, DaVinci Resolve, OBS and more) and tells you what to do next, by voice and on screen.

> **Early beta (v0.1.0).** Expect rough edges. The product name is a working name and may change.

## Download

**[Download Peekalong-Setup-0.1.0.exe (Windows)](https://github.com/activevj/alongo-releases/releases/latest/download/Peekalong-Setup-0.1.0.exe)**

All versions: [Releases](https://github.com/activevj/alongo-releases/releases)

SHA-256: `39e9117cfb69a1bcb021934f632e1e2fea28e8362a9d736efcf5c4d76a512a3c`

To verify in PowerShell: `Get-FileHash .\Peekalong-Setup-0.1.0.exe -Algorithm SHA256`

## Requirements

- Windows 10 or 11 only (for now)
- Your own Anthropic API key (or a Peekalong plan). You enter the key in the app on first run, and you pay Anthropic directly for usage.
- A microphone and speakers for voice coaching

## Install

1. Download the installer above and run it.
2. Windows SmartScreen may warn that the app is from an unrecognised publisher, because the beta installer is not code-signed yet. Choose **More info**, then **Run anyway**.
3. Start the app and paste your API key when asked.

## Privacy

- Your transcripts and notes stay on your PC.
- When you ask a question, your words and one screenshot go to Anthropic to get the answer. This is direct with your own API key, or through Peekalong's relay on a plan.
- The app also contacts GitHub to check for updates, and downloads its speech and voice models once (from GitHub and Hugging Face).
- No analytics.
- The older optional OpenAI mode sends data to OpenAI only if you set an OpenAI key.
## Feedback

Open an [issue](https://github.com/activevj/alongo-releases/issues) or message Vijay directly.

