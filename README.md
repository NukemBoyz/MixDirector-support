# MixDirector support

MixDirector is an audio mixer for Windows by ND Tech, available from the Microsoft Store.

- **Manual:** [MANUAL.md](MANUAL.md): set it up step by step, with pictures, and every feature in detail
- **Virtual audio cables:** [do you need one, and which?](#virtual-audio-cables)
- **Privacy policy:** [PRIVACY.md](PRIVACY.md)
- **Help or a problem to report:** [open an issue](https://github.com/NukemBoyz/MixDirector-support/issues).
  Say which version you have (Settings → Health & diagnostics shows it) and what you were doing. Issues are
  public, so leave out anything private.

## Virtual audio cables

A virtual audio cable is a sound device that exists only in software: whatever is played into its *Input* comes out
of its *Output*, where another program can record it. **The MixDirector app from the Microsoft Store doesn't include
or install one.** You can start without any, and add them when you need them.

### What needs a cable

| What you want to do | What you need |
|---|---|
| Mix microphones and other audio inputs | No cable |
| Listen on speakers or headphones | No cable |
| Send a mix to OBS Studio on the same PC | No cable: set an output to **OBS feed** |
| Give single apps (game, music, browser) their own channel | One cable, **or** a playback device you don't listen to, such as a monitor's HDMI audio |
| Bring in all other Windows sound (the *Windows audio* source) | One more cable, **or** another playback device you don't listen to |
| Send a mix to Discord, Teams, Zoom or a game as your microphone | One cable for each separate mix |
| Send a mix to a recorder or another program that records from a sound device | One cable for each separate mix |

Use each cable for one job only. Without a cable or spare device for apps, an app's channel can change its volume
but can't mix or route it.

### Which ones to get

These are made by [VB-Audio](https://vb-audio.com/Cable/), a separate company. Each download page shows the current
terms.

| Cables | You get | Cost | Link |
|---|---|---|---|
| **VB-CABLE** | 1 cable | Free to download; donations welcome | [vb-audio.com/Cable](https://vb-audio.com/Cable/) |
| **VB-CABLE A+B** | 2 more: Cable A and Cable B | You choose the price in VB-Audio's shop | [Get A+B](https://shop.vb-audio.com/en/win-apps/12-vb-cable-ab.html) |
| **VB-CABLE C+D** | 2 more: Cable C and Cable D | You choose the price in VB-Audio's shop | [Get C+D](https://shop.vb-audio.com/en/win-apps/24-vb-cable-cd.html) |

- **One job from the list above:** VB-CABLE.
- **Two or three jobs:** VB-CABLE and A+B. This covers apps, Windows audio and voice chat together.
- **Four or five jobs:** add C+D.

### A setup that uses them

| Cable | Job | Where to choose it |
|---|---|---|
| VB-CABLE | Your mix to voice chat | MixDirector: Settings → Audio → Outputs, B1 = **CABLE Input**. Discord: microphone = **CABLE Output** |
| Cable A | All other Windows sound | Settings → Audio → Audio capture, *Windows audio catch-all* = **CABLE-A Input** |
| Cable B | Apps with their own channel | Settings → Audio → Audio capture, *App capture device* = **CABLE-B Input** |
| Cable C | A second mix, for a recorder | Outputs, B2 = the cable's Input. Recorder: record from the cable's Output |
| Cable D | Spare | |

In MixDirector you always choose the cable's **Input**. The other program records from its **Output**.

### Installing a cable

1. Unzip the download, then right-click its setup program and choose **Run as administrator**.
2. Restart the PC.
3. Open Windows' Sound settings and check the default output is still your speakers or headphones. Windows may have
   switched it to the new cable, and then you hear nothing.
4. Start MixDirector and choose the cable as shown above.

VB-CABLE is donationware by VB-Audio; its home page is [www.vb-cable.com](https://www.vb-cable.com). VB-Audio is not
affiliated with MixDirector or ND Tech. For trouble with a cable's own installer, ask VB-Audio.

---

This repository holds only these support pages. MixDirector itself is closed source; its program code is not
published here.
