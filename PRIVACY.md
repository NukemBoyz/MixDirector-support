# MixDirector privacy policy

Effective date: December 16, 2026

MixDirector is an audio mixer for Windows made by ND Tech. This policy covers the MixDirector program for Windows
and the MixDirector Pro touch apps that control it.

## What MixDirector does not do

- It has no accounts and no sign-in.
- It sends nothing to ND Tech or anyone else: no usage statistics, no crash reports, no advertising, no tracking.
- It does not check for updates over the internet and connects to no web service of its own.
- It does not record or keep your audio. Sound from microphones, apps and devices is mixed in memory and played to
  the outputs you choose, then discarded.

## What stays on your PC

- **Settings** (your channels, outputs, buttons, camera presets, layout) are saved in a settings folder on your PC.
  They never leave it unless you make a backup file yourself.
- **Paired devices.** When you pair a phone, tablet or console with the 6-digit code, MixDirector keeps a key for
  that device so it can reconnect. You can forget a device in Settings → Remote & consoles at any time.
- **OBS password.** If you connect MixDirector to OBS Studio, the OBS WebSocket password is stored encrypted with
  Windows' own data protection for your Windows account.
- **Logs** about audio devices and errors are written to the settings folder to help with troubleshooting. They
  stay on your PC.
- **Support bundle.** Settings → Health & diagnostics can save a support file on your PC. It holds numbers about audio
  performance and hashed device tags, not names, addresses, pairing data or settings files. It is shared only if
  you send it to someone yourself.

## Network connections

MixDirector connects only where you set it up to:

- devices on your local network that you pair with it (MixDirector Pro, a browser remote). While remote control is
  on, MixDirector also answers MixDirector Pro devices that search the local network, so they can find this PC;
  nothing is controlled until a device is paired;
- programs and devices whose address you enter: OBS Studio (OBS WebSocket), Bitfocus Companion, OBSBOT Center,
  a Q-SYS Core;
- OBS on the same PC, through the "OBS feed" output, which is served only on this PC (127.0.0.1).

What passes over these connections is mixer control: channel names, levels, mutes, meter readings, button
states and camera commands. Audio is not sent to paired devices.

## Microphone

MixDirector uses a microphone only when you add it as a channel. Windows asks for, and can withdraw, permission
in Settings → Privacy & security → Microphone.

## Children

MixDirector collects no personal information from anyone, children included.

## Changes and contact

If this policy changes, the new version will be published at this address with a new effective date.
Questions: open an issue at https://github.com/NukemBoyz/MixDirector-support/issues (issues are public, so
please leave out anything private).
