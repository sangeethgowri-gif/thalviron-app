# Thalviron
A free voice and chat assistant for Windows with 37 agents. ORION is the one you talk to; ORION passes each job to the right agent. Version 0.4.0, by Frostglizzy, Sri Lanka.

**Not yet tested:** the microphone with a new user, and signing in to ChatGPT or Gemini in this version.

## What you need
- Windows 10 or 11 (64-bit), 8 GB memory or more recommended, a microphone
- Internet, and your own ChatGPT account or your own free Google Gemini key. Thalviron comes with no account and no key.
- The download is about 630 MB

## Install
1. Open **Releases** on this page and download `Thalviron-0.4.0-setup.exe`.
2. Run it. The installer is **not code-signed**, so Windows may warn that the publisher is unknown. Only continue if you downloaded it from this page (More info, then Run anyway).

## Use
1. Open Settings and connect your AI: ChatGPT account or Gemini key.
2. Press Talk and say "Orion, what can you do?", or type in the chat box.
3. Say "stop" to interrupt, or "end conversation" to close the microphone.

## Safety
- Mouse and keyboard control is off until you say "enable desktop control". While it controls the PC, say "stop", press Esc, or move the mouse to the top-left corner.
- Deleting, buying, sending, posting and restarting ask for your approval. Read the request before you approve.
- The assistant can mishear or be wrong. Check important work and keep backups. Do not ask it to type passwords or card numbers.

## Privacy
Speech is turned into text on your PC. What you type or say, and any file text or screen picture needed for your request, is sent to the AI you chose, under that company's terms. On Google's free tier your prompts may be used to improve Google's products. There is no Thalviron server, account, advertising or tracking. Chats, settings and memory stay in `%LOCALAPPDATA%\THALVIRON\data`; keys are encrypted with Windows.

## Uninstall
Windows Settings, Apps, Installed apps, Thalviron, Uninstall. To remove your chats and settings too, delete the folder `%LOCALAPPDATA%\THALVIRON\data`.

## Licences
Thalviron is free, under the Apache-2.0 licence, without warranty. It includes **eSpeak NG, licensed GPL-3.0-or-later** (built into the sherpa-onnx library). Licence text: [LICENSE-espeak-ng-GPL-3.0.txt](LICENSE-espeak-ng-GPL-3.0.txt). Source code of the version used: https://github.com/csukuangfj/espeak-ng/archive/ed530aa113046142eb5115cf2fc9157854d0ffe1.zip
Source and build scripts of the library that contains it: https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8
The Supertonic voice model has use restrictions that also apply to you. All parts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
