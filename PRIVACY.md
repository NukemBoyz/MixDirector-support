# MixDirector privacy policy

Effective date: December 22, 2026

MixDirector is an audio mixer for Windows made by ND Tech. This policy covers the MixDirector program for Windows
from the Microsoft Store.

## What MixDirector does not do

- It has no accounts and no sign-in.
- It sends nothing to ND Tech or anyone else: no usage statistics, no crash reports, no advertising, no tracking.
- It does not check for updates over the internet and connects to no web service of its own.
- It does not record or keep your audio. Sound from microphones, apps and devices is mixed in memory and played to
  the outputs you choose, then discarded.

## What stays on your PC

- **Settings** (your channels, outputs, buttons, camera presets, layout) are saved in a settings folder on your PC.
  They never leave it unless you make a backup file yourself.
- **OBS password.** If you connect MixDirector to OBS Studio, the OBS WebSocket password is stored encrypted with
  Windows' own data protection for your Windows account.
- **Logs** about audio and errors are written to the settings folder to help with troubleshooting. They can name your
  audio devices, cameras, channels, apps and the addresses you entered. They stay on your PC.
- **Support bundle.** Settings → Health & diagnostics can save a support file on your PC. It holds numbers about audio
  performance, your routing and hashed device tags, not names, addresses or settings files. It is shared only if
  you send it to someone yourself.
- **Copy diagnostics and performance recordings.** These are made only when you ask for them, and stay on your PC. They do
  name things: your outputs, cameras, some apps and network addresses, and a recording also names your PC and its busiest
  programs. Look through them before you share them.

## Network connections

MixDirector connects only where you set it up to:

- programs and devices whose address you enter: OBS Studio (OBS WebSocket), Bitfocus Companion, a Q-SYS Core. What
  passes is control: scene names, recording and streaming states, button presses, camera commands and, for the card-game
  overlay, the player names you typed;
- OBS on the same PC, through the "OBS feed" output. This one carries sound: the mix you send to that output. It is
  offered only on this PC (127.0.0.1) and refuses web pages, but any program running on this PC could read it, as it could
  record any other sound on the PC. It is on while an output is set to **OBS feed**; choose another device for that output
  to switch it off.

MixDirector takes no connections from other devices on your network.

## Microphone

The first time MixDirector starts, it puts your default microphone on the first channel and sends it to the "OBS feed"
output, so it is ready for OBS. You don't hear it, and it stays inside your PC: it is only heard where a program on this PC, normally OBS, reads that
output. Remove or change that channel at any time. After that, MixDirector uses only the microphones you add. You can switch off microphone access for desktop
programs in Windows' Settings → Privacy & security → Microphone.

## Children

MixDirector collects no personal information from anyone, children included.

## Changes and contact

If this policy changes, the new version will be published at this address with a new effective date.
Questions: open an issue at https://github.com/NukemBoyz/MixDirector-support/issues (issues are public, so
please leave out anything private).
