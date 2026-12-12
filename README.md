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
- Your own Anthropic API key. You enter it in the app on first run. You pay Anthropic directly for usage.
- A microphone and speakers for voice coaching

## Install

1. Download the installer above and run it.
2. Windows SmartScreen may warn that the app is from an unrecognised publisher, because the beta installer is not code-signed yet. Choose **More info**, then **Run anyway**.
3. Start the app and paste your API key when asked.

## Privacy

- Transcripts and session data stay on your computer.
- Screenshots and questions you send to the coach go to Anthropic's API using your key, and are handled under Anthropic's terms.
- The app does not send your data to anyone else.

## Feedback

Open an [issue](https://github.com/activevj/alongo-releases/issues) or message Vijay directly.
