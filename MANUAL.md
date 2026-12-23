# MixDirector manual

For MixDirector 1.0.5. Version 1.0.4 looks nearly the same; a few details differ.

MixDirector is a virtual audio mixer for Windows. It brings your microphones, apps and Windows sound into one mixer,
sends separate mixes to your speakers, headphones, OBS and chat apps, and adds a deck of programmable buttons and
PTZ camera control for streaming and live production.

![The MixDirector mixer](images/manual/manual-mixer-full.png)

This manual has two parts. New to MixDirector? Start with the first.

**[Set it up, step by step](#set-it-up-step-by-step)**: from install to a working stream, in simple steps.
- [Stage 1: Audio](#stage-1-audio)
- [Stage 2: OBS](#stage-2-obs)
- [Stage 3: Cameras](#stage-3-cameras)

**Reference**: every part of MixDirector in detail.

1. [Install MixDirector](#1-install-mixdirector)
2. [Virtual audio cables](#2-virtual-audio-cables)
3. [Basic control: inputs, apps and labels](#3-basic-control-inputs-apps-and-labels)
4. [Outputs, routing and channel settings](#4-outputs-routing-and-channel-settings)
5. [Control Deck and OBS](#5-control-deck-and-obs)
6. [Cameras](#6-cameras)
7. [Niche settings](#7-niche-settings)
8. [Bitfocus Companion](#8-bitfocus-companion)
9. [When something is wrong](#9-when-something-is-wrong)
10. [Keyboard shortcuts](#10-keyboard-shortcuts)

### How to read this manual
- Words in **bold** are the names of buttons and settings exactly as MixDirector shows them.
- **Settings → Audio → Outputs** means: open the **Settings** page, then **Audio**, then find **Outputs**.
- The pictures have **numbered yellow markers**. The numbered list under each picture explains each marker.
- **✓ Check** says what you should see or hear once a step has worked.
- Boxes like these hold advice:

> **Tip:** a quicker or better way to do something.

> **Note:** something good to know.

> **Careful:** something that can cost you sound, a stream or a recording if you get it wrong.

The pictures show an example setup: a microphone, a game, music and voice chat, played to speakers (**A1**),
headphones (**A2**) and a stream (**B1**). Your device and channel names will be different.

## Set it up, step by step

This part takes you from a fresh install to a working stream in three stages. Do them in order. Every step says
why it matters, what to click, and ends with a **✓ Check** so you know it worked before you move on. If you only
want a better mix for your own ears, stop after Stage 1.

- [Stage 1: Audio](#stage-1-audio): sound in, mixed, and out to your speakers or headphones (steps 1–9).
- [Stage 2: OBS](#stage-2-obs): your mix into OBS without a cable, and buttons that switch scenes (steps 10–14).
- [Stage 3: Cameras](#stage-3-cameras): move PTZ cameras and tie them to your OBS scenes (steps 15–19).

### Stage 1: Audio

#### What MixDirector does
MixDirector takes sound **in** from your microphone, your apps and Windows, and mixes it. It sends separate mixes
**out**: **A1–A3** are things you listen to (speakers, headphones), **B1–B2** are things you send to other
programs (OBS, Discord).

Words you'll meet:
- **Channel** (or **input**): one sound with its own fader, for example your mic or a game. Channels are the cards on
  the left of the **Mixer** page.
- **Output**: one of the five mixes, **A1**, **A2**, **A3**, **B1** and **B2**. Some mixers call them **buses**.
  They're the cards on the right.
- **Routing**: choosing which outputs a channel plays to, with the **A1 A2 A3 B1 B2** buttons on each channel. A lit
  button means "this channel plays there".
- **Virtual audio cable**: a pretend sound card that carries sound from one program to another
  ([more](#what-a-cable-is)).
- **Loopback**: recording what a speaker or other playback device is playing.

#### Step 1: Install MixDirector and, if you need one, a cable
**Why:** MixDirector needs nothing else for your mic or for OBS. Windows sound and single apps reach it through a
virtual cable.

1. In the Microsoft Store, search for **MixDirector** and choose **Get**.
2. Decide whether you need a cable:

   | You want | You need |
   |---|---|
   | Your mic, and your mix in OBS | No cable |
   | Windows sound and games in the mix | One cable |
   | Single apps (a browser, Spotify) on their own fader too | A second cable, or a spare output you don't listen to, such as a monitor's speakers |
   | Your mix in Discord, Teams or Zoom as their microphone | One more cable for each |

3. MixDirector doesn't install cables for you. To install the free **VB-CABLE**: download it from
   https://vb-audio.com/Cable/, unzip it, right-click `VBCABLE_Setup_x64.exe` → **Run as administrator** →
   **Install Driver**. Then restart the PC.
4. After the restart, open Windows **Settings → System → Sound**. If **Output** now shows the cable, set it back to
   your speakers or headphones.
5. Start **MixDirector** from the Start menu.

**✓ Check:** the top right of MixDirector shows a green dot and **Audio running**.

**If it doesn't work:** see [Installing VB-CABLE](#installing-vb-cable) and [Configuring a cable](#configuring-a-cable).

> **Note: MixDirector lives in the tray** (the icons by the clock). Closing its window keeps your sound flowing. To
> stop it, right-click the tray icon and choose **Exit**. Never end it from Task Manager ([why](#first-start)).

#### Step 2: Run Guided audio setup
**Why:** it makes the three basic choices in one go: where you listen, which cable catches Windows sound, and where
single apps go.

1. Open **Settings** → **Audio**. Under **Audio capture**, press **Guided audio setup...**.
2. Make the three choices shown below, read **Review**, then press **Apply on next launch**.
3. Right-click the MixDirector tray icon → **Exit**. Start MixDirector again from the Start menu.

![Guided audio setup](images/manual/manual-guided-setup.png)

1. **Listen on A1:** your speakers or headphones.
2. **Capture Windows audio:** your cable (for VB-CABLE, **CABLE Input**). This is the *catch-all*: it catches every
   sound that has no channel of its own.
3. **Capture individual apps** (optional): a second cable, or a real output you don't listen to. MixDirector picks a spare
   device by itself on its first start, so you can leave **Keep current selection**. If that spare device is the cable you
   chose above, the cable moves to its new job and MixDirector looks for another spare one.
4. **Review** shows exactly what will change. Your levels, mutes and routes are kept.
5. **Apply on next launch** saves it; it takes effect when MixDirector starts again. **Cancel** changes nothing.

No cable yet? The window says "No virtual cable detected." Skip this step and do Step 3; come back after installing
one.

**✓ Check:** after the restart, **Settings → Audio** shows your cable under **Windows audio catch-all**, and your
speakers or headphones next to **A1** under **Outputs**.

**If it doesn't work:** see [Using cables in MixDirector](#using-cables-in-mixdirector).

#### Step 3: Choose where you listen (A1)
**Why:** **A1** is the mix you hear. If it plays to the wrong device, you hear nothing.

1. Open the **Mixer** page.
2. Click the background of the **A1** card on the right (not its fader). Its details open on the right.
3. Under **PLAYS TO**, choose your speakers or headphones.

![Choosing where A1 plays](images/manual/manual-setup-a1-output.png)

1. **The A1 card.** Click its background to open its details.
2. **PLAYS TO:** the device this output plays on.
3. **MIX:** every channel you'll hear in A1, each with its own level.

> **Tip:** pick a device you never unplug. MixDirector's timing follows A1's device, so a headset that's often
> unplugged makes a poor A1.

**✓ Check:** the A1 card shows your device's name under its title, and the top bar still says **Audio running**.

#### Step 4: Add your microphone
**Why:** your voice gets its own fader, mute and voice clean-up.

MixDirector may have done this already: on a first start it puts Windows' default microphone on a channel called
**Mic**. If you have one, go to action 3.

1. Press **+ Add input** at the top of the **Mixer** page. A new channel appears at the end of the inputs, and the
   list of sources opens for it.
2. Choose **Microphones / Inputs**, click your microphone, then press **Use this source**.

   ![Choosing a microphone](images/manual/manual-setup-add-mic.png)

   1. **Microphones / Inputs** lists recording devices.
   2. **Your microphone.** Nothing changes until you press the next button.
   3. **Use this source** puts it on the channel.

   Closed the list without choosing? The new channel stays empty, and its source line says **Choose a source…**.
   Click that to open the list again.

   ![A new, empty channel and its details](images/manual/manual-setup-new-input.png)

   1. **+ Add input** makes a new channel at the end of the inputs and opens the list of sources for it.
   2. **Choose a source…** on an empty channel opens the list again.
   3. **Change source…** in a channel's details (its **⚙**) opens the same list, for any channel.

3. In the mic's details, turn on **Mic mode (noise gate and compressor)**, then the **Noise gate** and **Compressor**
   switches that appear under it. The gate keeps keyboard and fan noise out; the compressor evens out loud and quiet
   speech ([details](#channel-settings-the-details-panel)).
4. Leave the mic's **A1** button off if you listen on speakers, or you'll hear yourself and may get a howl.

**✓ Check:** talk. The small dot before the channel's name lights green and its meters move.

**If it doesn't work:** see [Microphones and multichannel interfaces](#microphones-and-multichannel-interfaces).

#### Step 5: Bring in Windows sound
**Why:** games, system sounds and every app without its own channel come in together on one channel, the
**catch-all**.

If you chose a cable under **Capture Windows audio** in Step 2, most of this is done. While MixDirector runs it makes
that cable Windows' default output and records it.

1. Find the channel whose source line says **Windows audio (everything else)**. If there isn't one, press
   **+ Add input**, choose **Windows Audio**, then **Use this source**.
2. Light its **A1** button. A Windows audio channel that Guided audio setup made starts a little low (−12 dB): move its
   fader up if you like.
3. Had MixDirector made a channel named **Desktop** (source line **Loopback ·** and your cable)? It does that on a
   first start when Windows is already playing into a cable. When you choose that cable for Windows audio (in Step 2,
   or in **Settings → Audio**), the Desktop channel becomes the Windows audio channel, so the sound isn't caught twice.
   You don't need to do anything.

**✓ Check:** play a video in your browser. The Windows audio channel's meters move and you hear the video on A1,
once.

> **Note:** while MixDirector runs, Windows shows the cable as its sound output. That is correct: leave it. When you
> exit MixDirector from the tray, Windows gets its old output back.

**If it doesn't work:** see [Using cables in MixDirector](#using-cables-in-mixdirector).

#### Step 6: Put one app on its own fader
**Why:** so you can turn music down without turning the game down, or keep a browser off the stream.

This needs an **App capture device**: a second cable, or a real output you don't listen to (it's muted while apps are
captured on it). MixDirector may have picked one already: look in **Settings → Audio → App capture device**, and change it
there if you do listen to that device.

1. Start the app. Any app with an open window is in the list; one that only sits in the tray shows up while it plays.
2. Press **+ Add input** (or click **Choose a source…** on an empty channel) and choose **Applications**. Pick the
   app, then **Use this source**.
3. Light the outputs it should play to, for example **A1** for your speakers.

![An app on its own channel](images/manual/manual-setup-app-channel.png)

1. **The channel's name.** Click it to rename the channel ([Step 7](#step-7-name-your-channels)).
2. **The source:** "App" and the program's name.
3. **Routing:** where this app is heard. Here: A1, A2 and B1 (the stream).
4. **The fader** sets this app's level only.
5. **MUTE** silences it everywhere; **SOLO** lets you hear only this channel.

**✓ Check:** move the app's fader. Only that app gets louder or quieter; the Windows audio channel no longer moves
when the app plays.

**If it doesn't work:** see [Capturing apps](#capturing-apps-browser-vlc-games). Without an App capture device the
channel's fader only changes the app's Windows volume.

#### Step 7: Name your channels
**Why:** names show on the cards, in tooltips and on the Control Deck. "Music" is easier to find than "Input 3".

1. Click a channel's name at the top of its card and type, for example "Mic", "Game", "Music". Click anywhere else
   when you're done.
2. Name the outputs the same way: "Speakers" for A1, "Stream" for B1.

**✓ Check:** hover over a channel's **A1** button. Its tooltip shows the output's new name.

#### Step 8: Check your levels
**Why:** sound that is too loud *clips*: it crackles and distorts, and no fader can repair it afterwards.

The two bars beside each fader are its **meters** (left and right side). Their colour tells you the level:
- **Green:** fine. Speech should sit high in the green.
- **Yellow:** loud. A short touch on a loud word is fine.
- **Red at the top:** too loud. The thin light above the bars turns red, and stays red, once the sound has clipped.

![A healthy level and one that is too loud](images/manual/manual-setup-levels.png)

1. **Healthy:** the mic's meters sit in the green.
2. **Too loud:** the game's meters reach the red, and its clip light above them is red.

To fix a level that is too loud, turn the **source** down first (the app's own volume, your mic's gain in Windows or
on your interface), then the fader. Click the red light to clear it.

> **Note:** the numbers beside each fader (+12 to −60) belong to the fader, not to the meters.

**✓ Check:** after a few minutes of normal use, no clip light is red.

#### Step 9: Check it all works
A two-minute test before you move on:

1. Play music in your browser. You hear it, and the meters move on its channel (or the Windows audio channel) and
   on the **A1** card.
2. Talk. The mic's meters move, and you don't hear yourself on your speakers.
3. Press **MUTE** on the music's channel: the music stops. Press it again.
4. Press **Restart audio** at the top right. After a moment of silence, everything plays again.

**✓ Check:** all four did what they say. Then save your work: **Settings → Backup & restore → Export backup…**.

**If it doesn't work:** see [When something is wrong](#9-when-something-is-wrong).

### Stage 2: OBS
You need OBS Studio 28 or later, on this PC.

#### Step 10: Connect MixDirector to OBS
**Why:** with this link MixDirector can add your mix to OBS for you, and its buttons can switch scenes and start the
stream. OBS calls this link its **WebSocket server**: a control connection that is built into OBS.

In OBS:

1. Open **Tools → WebSocket Server Settings**.
2. Tick **Enable WebSocket server**. Leave **Server Port** at **4455** and **Enable Authentication** ticked.
3. Press **Show Connect Info** and copy the **Server Password**. Close both windows with **OK**.

In MixDirector:

4. Open **Settings → Integrations** and find the **OBS** card.
5. Fill it in as shown, then press **Save OBS connection**.

![Settings → Integrations → OBS, connected](images/manual/manual-settings-obs.png)

1. Tick **Control OBS**.
2. **OBS computer address:** keep **127.0.0.1** ("this PC").
3. **WebSocket port:** **4455**, as in OBS.
4. **WebSocket password:** paste the password from OBS. Once saved, the box empties and the line under it says
   **A password is saved.**
5. **Save OBS connection.** **Forget password** removes a saved password.
6. **The status** says **OBS connected**, with the address, when the link works.

**✓ Check:** the status line says **OBS connected**.

**If it doesn't work:** check that OBS is open, that the port matches, and paste the password again (a space copied at
the end makes it a different password). More in [Connecting OBS with WebSocket](#connecting-obs-with-websocket).

#### Step 11: Send your mix to OBS (no cable)
**Why:** one output becomes your stream mix. OBS records exactly what you send it, and you choose what goes in.

1. On the **Mixer** page, click the background of the **B1** card. Name it "Stream".
2. Under **PLAYS TO**, choose **OBS feed (no cable needed)**. On a new install B1 already plays to it.
3. With OBS open, press **Add to OBS**. MixDirector adds a Media Source called **MixDirector B1** to every scene in OBS,
   so your mix is heard whichever scene is live. (A source an earlier version named **MixDeck B1** is reused, not added
   twice.)
4. Light **B1** on every channel that belongs on the stream: mic, game, music. Leave it off for anything private.

![An output set to the OBS feed](images/manual/manual-obs-feed.png)

1. **PLAYS TO:** **OBS feed (no cable needed)**.
2. **Add to OBS** adds the source to every OBS scene. It needs the link from Step 10.
3. Without that link, paste this address into an OBS **Media Source** by hand ([how](#the-obs-feed-output)): untick
   **Local File**, paste it as **Input**.
4. **B1** lit on a channel puts it in the stream. The small dot on Music's **B1** means its stream level differs
   from 0 dB…
5. …here −8 dB: music quieter on stream than in your headphones. Set this in the output's **MIX** list.

**✓ Check:** the line under **Add to OBS** says the source was added, and a few seconds later **OBS is playing this
output.** In OBS's **Audio Mixer**, **MixDirector B1** moves when you talk.

> **Note:** OBS hears the feed about a tenth of a second late. You don't hear the feed through OBS: you hear your mix
> on A1, as before.

**If it doesn't work:** see [The OBS feed output](#the-obs-feed-output).

#### Step 12: Stop double audio in OBS
**Why:** OBS can capture your desktop and mic by itself. If it does that *and* gets them in your mix, they're
recorded twice, which sounds like an echo.

In OBS:

1. Open **Settings → Audio**. Under **Global Audio Devices**, set **Desktop Audio** and **Mic/Auxiliary Audio** to
   **Disabled**. Press **OK**.
2. In each scene, remove any other audio source for a sound that's already in your mix, for example an **Audio Input
   Capture** of your mic.

**✓ Check:** in OBS's **Audio Mixer**, only **MixDirector B1** moves when you talk.

#### Step 13: Build a page of scene buttons
**Why:** a scene is one OBS layout ("Gameplay", "Be right back"). Buttons switch scenes with one click, without
hunting through OBS.

1. Open the **Control Deck** page and choose **Edit buttons**. While Edit is on, clicking a button opens its settings
   and nothing is pressed.
2. Press **+ Add page**, then **Page settings**. Type the **Page name** "Scenes", choose **Grid columns** and **Grid
   rows**, and press **Save page**.
3. Click an empty slot (**+**). The editor, **Set up a button**, opens:

   ![The button editor, set to an OBS scene](images/manual/manual-button-editor-obs.png)

   1. **Choose a button:** the slot you're editing.
   2. **Button name:** the text on the button. Two or three words.
   3. **Choose icon...** picks a picture for it ([Icons](#icons)).
   4. **What should it do?** → **OBS scene (Program or Preview)**.
   5. **OBS scene:** pick the scene. The list comes from OBS.
   6. **Put it on** → **Program: live at once**.
   7. **Appearance (optional):** colours, or a few letters (they show when the icon is set to **No visual icon**).
   8. **Save buttons** saves the button.

4. Do the same for each scene. Quicker: right-click a finished button → **Duplicate**, then change only its name and
   scene.
5. Choose **Use buttons** when you're done.

![A page of scene buttons](images/manual/manual-setup-scene-page.png)

1. **Use buttons** to press them, **Edit buttons** to change them.
2. **The page:** "Scenes". The list and **‹ ›** switch pages.
3. **The live scene** is blue and says **PROGRAM**.
4. **The status line** reports the OBS link and every press.

**✓ Check:** click another scene's button. OBS switches to that scene, and the button turns blue and says **PROGRAM**.

**If it doesn't work:** a dimmed button means OBS control is off (Step 10). More in [OBS buttons](#obs-buttons) and
[Best practices for naming OBS scenes](#best-practices-for-naming-obs-scenes).

#### Step 14: Use the deck safely during a show
**Why:** a wrong click during a show can end the stream.

- Set up and test buttons before you go live. During the show, stay in **Use buttons**.
- For stream and record buttons choose **What should it do?** → **OBS Cut, streaming or recording**, then an **OBS
  command** such as **Start streaming** or **Stop streaming**. Start and stop are separate buttons.
- Put **Stop streaming** on another page, or far from the scene buttons, so a slip can't end the stream.
- Each press is sent once. If MixDirector can't confirm it, the status line says so and nothing is repeated. Look at
  OBS before you press again.
- **Float deck** opens the deck in its own window, for a second screen ([Pages](#pages)).

**✓ Check:** make a **Start recording** button and press it. OBS starts recording and the button shows **REC**. Stop
the recording in OBS, or with a **Stop recording** button.

### Stage 3: Cameras
**PTZ** means pan (turn left and right), tilt (up and down) and zoom. A **preset** is a saved camera position you
can go back to with one tap. MixDirector moves the camera; OBS shows its picture.

#### Step 15: Check your camera works with MixDirector
**Why:** MixDirector moves only cameras it can talk to.

| Camera | How it connects |
|---|---|
| **OBSBOT Tiny SE** | USB. OBSBOT Center isn't needed. |
| **Huddly IQ**, **Huddly GO** | USB. No Huddly software is needed. Their zoom is digital: zoom in before you pan. |
| Other USB cameras with standard pan, tilt and zoom | USB |

A plain webcam shows up too. MixDirector connects to it and says that it has no pan, tilt or zoom to control.

1. Plug the camera into this PC.
2. In OBS, add its picture: **Sources → + → Video Capture Device**, then choose the camera.

**✓ Check:** the camera's picture shows in OBS.

#### Step 16: Put a camera on a tab
**Why:** the Camera page has eight tabs, **Cam 1** to **Cam 8**. Each tab holds one camera.

1. Open the **Camera** page and click an empty tab. Press **Find cameras**.

   ![An empty camera tab](images/manual/manual-setup-camera-empty.png)

   1. **An empty tab** says **Empty** under its name.
   2. **Find cameras** lists the cameras this PC can control.

2. Pick your camera and press **Use for Cam 4** (the button names your tab).

   ![Choosing a camera for a tab](images/manual/manual-find-cameras.png)

   1. A camera already on another tab says so: **remove it there first**. A camera can be on one tab only.
   2. **Pick a free camera.** USB cameras plugged into this PC are listed by themselves.
   3. **Use for Cam 4** puts it on the tab.

3. In **Name**, type where the camera points, for example "Desk" or "Stage".

**✓ Check:** the tab shows the camera with a green dot, and the line beside **Camera** at the top says **ready**.

**If it doesn't work:** see [Putting cameras on tabs](#putting-cameras-on-tabs) and the camera rows in
[When something is wrong](#9-when-something-is-wrong).

#### Step 17: Move and zoom
**Why:** to frame your shot from your desk.

1. **Hold** an arrow under **Pan & tilt** to move, and let go to stop. The arrow keys work too, once
   you have clicked one of the arrows. The button in the middle re-centres the camera.
2. **Speed** sets how fast held moves go.
3. Hold the zoom buttons or drag the **Zoom** slider. **Widest** zooms all the way out, **Tightest** all the way in.

The picture in [The Camera page](#the-camera-page) shows each of these (markers 5 to 7).

**✓ Check:** the camera moves in OBS while you hold an arrow, and stops when you let go.

#### Step 18: Save and recall presets
**Why:** a preset brings a camera back to a shot with one tap, even mid-show.

1. Move and zoom the camera to a shot you like.
2. **Hold** a preset button for 2 seconds. It says "Keep holding to save…", then "Saved". (In Full view you can press
   **Save** beside it instead.)
3. **Tap** a preset to go back there.
4. **Rename presets** (under the presets) gives them names such as "Wide" or "Desk".

**✓ Check:** move the camera away, then tap the preset. The camera goes back to the saved shot.

> **Tip:** save preset 1 as your widest safe shot on every camera. When something goes wrong mid-show, one tap gets
> you a usable picture.

#### Step 19: Camera buttons and OBS scenes together
**Why:** one tap puts a camera on screen: the right OBS scene, with the camera where you want it.

1. In OBS, make a scene for each camera and put the camera's name in it, for example "Desk", "Desk camera" or
   "Cam - Desk" for the camera named "Desk". MixDirector then fills in the scene for you. If two scenes could be meant
   (say "Desk wide" and "Desk close" are both there) or none has the name, you pick the scene from the list in step 3.
2. On the Camera page, under **Camera buttons**, press **Add** beside **Button 1** (in Deck view: **Add button**). The editor
   opens, already set to that camera's OBS scene.
3. Check the scene. **Put it on** is already **Program: live at once**; leave it unless you use OBS's Studio Mode.
   Press **Save buttons**.

![A new camera button](images/manual/manual-camera-button.png)

1. The editor says where the button is kept: on this camera's page, and on the Control Deck page **Camera buttons**.
2. With OBS control on, both buttons start as an **OBS scene** button: the first for this camera, the second for any
   other scene you choose, such as a wide shot. (If OBS is in Studio Mode, the second starts as an OBS **Cut** button.)
3. **The scene** is already set to the OBS scene named like the camera, when there is one. Check it.
4. **Put it on** starts on **Program: live at once**. Choose **Preview** only if you work in Studio Mode.

To move the camera *and* switch the scene with one press, make a Control Deck button with **What should it do?** →
**Run a short macro**: step 1 **Recall a camera preset**, step 2 **OBS scene (Program or Preview)**.

**✓ Check:** tap the camera button. OBS switches to that camera's scene.

**If it doesn't work:** see [Camera buttons and OBS](#camera-buttons-and-obs) and [Actions](#actions).

---

The rest of this manual is the **reference**: every part of MixDirector in detail, in the order you meet them.


## 1. Install MixDirector

### What you need
- Windows 10 (version 2004 or later) or Windows 11, 64-bit.
- For OBS control and the OBS feed: OBS Studio 28 or later (it has the WebSocket server built in).
- For the Camera page: a supported camera (see [Cameras](#6-cameras)).
- For sending your mix to Discord, Teams or Zoom as a microphone: a virtual audio cable (see
  [Virtual audio cables](#2-virtual-audio-cables)).

### From the Microsoft Store
Search for **MixDirector** in the Microsoft Store and choose **Get**. The Store keeps it up to date.

> **Note:** MixDirector does not install virtual audio cables. If you need one, install it yourself
> ([Installing VB-CABLE](#installing-vb-cable)).

### First start
On a first start MixDirector makes a safe starting mix:
- five channels, **Input 1** to **Input 5**;
- Windows' default microphone on the first one, named **Mic** and sent only to **B1**, so you don't hear yourself;
- **B1** playing to the **OBS feed (no cable needed)**, so your mic is ready for OBS: one press of **Add to OBS** puts
  it there ([Step 11](#step-11-send-your-mix-to-obs-no-cable)). The feed is only reachable from this PC;
- **A1** playing on Windows' default speakers or headphones;
- a spare playback device as the **App capture device**, if there is one nothing plays to (a virtual cable first). Its own
  speakers, if it has any, are muted while an app is captured on it;
- if Windows was playing into a virtual cable, that cable captured on a channel named **Desktop** and played on A1, so
  you hear what you heard before. When you later choose that cable for Windows audio, this channel becomes the Windows
  audio channel.

These defaults are made only when MixDirector has no settings yet; they never change a setup you already have.

Then follow [Set it up, step by step](#set-it-up-step-by-step), from
[Step 2](#step-2-run-guided-audio-setup).

> **Note: MixDirector lives in the tray.** Closing the window keeps it running, so your sound keeps flowing. To stop
> it, right-click the tray icon and choose **Exit**: every app goes back to its normal Windows output, and Windows'
> default output is put back as it was.

> **Careful:** don't end MixDirector from Task Manager. It then can't give Windows its default output back, and you
> may hear nothing until you set Windows' output to your speakers yourself.

**Start with Windows:** **Settings → Integrations → Windows startup**. Press **Open Windows start-up settings** and switch
MixDirector on there.

### Uninstalling
First exit MixDirector from its tray icon (don't skip this: Windows can remove a running program, and your sound then
stays on the cable), so every app and Windows' default output go back to normal. Then uninstall
it from Windows' installed apps. Windows removes its settings with it: export a backup first if you may want them again.

A cable you installed (VB-CABLE or others) stays installed; remove it from Windows' installed apps ("VBCABLE, The
Virtual Audio Cable").

---

## 2. Virtual audio cables

### What a cable is
A virtual audio cable is a pretend sound card. It has two ends that show up in Windows like real devices:

| End | Where Windows lists it | Example name (VB-CABLE) | What it does |
|---|---|---|---|
| Input | Playback devices | **CABLE Input** (VB-Audio Virtual Cable) | Whatever plays into it… |
| Output | Recording devices | **CABLE Output** (VB-Audio Virtual Cable) | …comes out here, like a microphone. |

So a program that *plays* into **CABLE Input** can be *recorded* by another program from **CABLE Output**. That is how
sound moves between programs that have no other way to talk to each other.

> **Tip:** remember it as "**Input** is where sound goes **in**, **Output** is where it comes **out**". You almost
> always *play to* a cable's Input and *record from* its Output.

### How many you need
Count one cable for each line marked *yes* that you want to use:

| What you want | Cable needed? |
|---|---|
| Microphones, USB interfaces into MixDirector | No |
| Listening on speakers or headphones | No |
| Your mix into OBS | No: use the [OBS feed](#the-obs-feed-output) output (or a cable, if you prefer) |
| Windows sound and games into MixDirector (**Windows audio catch-all**) | Yes, or a spare playback device you don't listen to |
| Single apps on their own channel (browser, VLC, Spotify…; the **App capture device**) | Yes, or a spare playback device you don't listen to |
| Your mix into Discord, Teams, Zoom as their microphone | Yes, one for each mix |

A typical streaming PC (Windows sound + apps on their own channels + Discord, with OBS on the OBS feed) uses
**three cables**, or two cables and a spare output such as an unused HDMI monitor speaker.

### Installing VB-CABLE
VB-CABLE is made by VB-Audio, not by MixDirector. It is donationware: the first cable is free to use, and all
participations are welcome. Its origin: **www.vb-cable.com**.

- **VB-CABLE:** download it from https://vb-audio.com/Cable/, unzip it, right-click
  `VBCABLE_Setup_x64.exe` → **Run as administrator** → **Install Driver**, then restart the PC.
- **More cables:** VB-Audio sells VB-CABLE **A+B** and **C+D** (two cables each, you choose the price):
  https://shop.vb-audio.com/en/win-apps/12-vb-cable-ab.html and
  https://shop.vb-audio.com/en/win-apps/24-vb-cable-cd.html. They show up as **CABLE-A Input / CABLE-A Output** and so on.
- Other free cables exist (VB-Audio Hi-Fi Cable, Virtual Audio Cable Lite for home use). MixDirector works with any
  cable Windows lists, but only VB-CABLE has been tested with it.

### Configuring a cable
Do this once after installing any cable, **with MixDirector closed** (tray → **Exit**):

1. **Check Windows' default output.** Cable installers often make the new cable Windows' default output, so you hear
   nothing. Open Windows **Settings → System → Sound** and set **Output** back to your speakers or headphones.
   MixDirector remembers the default it finds at start and gives it back when it exits.
2. **Match the sample rate on both ends.** Open the classic Sound control panel (Windows Settings → System → Sound →
   **More sound settings**). On the **Playback** tab open the cable's Input → **Properties → Advanced** and choose
   **2 channel, 24 bit, 48000 Hz**. On the **Recording** tab do the same for the cable's Output.
3. Leave **Exclusive mode** options as they are.
4. Start MixDirector and press **Settings → Audio → Refresh device list** if the cable isn't listed yet.

> **Careful:** some cables (Hi-Fi Cable, CABLE-A/B) pass samples through unconverted. With different sample rates on
> the two ends the sound comes out at the wrong pitch, with dropouts. Step 2 prevents that.

### Using cables in MixDirector
A cable can do one job at a time. Give each one a job in **Settings → Audio**:

![Settings → Audio](images/manual/manual-settings-audio.png)

1. **Guided audio setup...** sets the first jobs for you, step by step ([below](#guided-audio-setup)).
2. **Windows audio catch-all**: the cable that catches Windows' sound and every app without a channel of its own.
   MixDirector makes this cable's Input Windows' default output while it runs and records the other end.
3. **App capture device**: where single apps (a browser, VLC, Spotify) are moved so each can have its own channel.
   Use another cable, or a real output you don't listen to (here a monitor's speakers): it's muted while apps are
   captured on it.
4. **Refresh device list** after plugging in a device or installing a cable.
5. **Outputs**: where each of the five outputs plays ([Outputs](#outputs)). To send a mix to OBS, choose **OBS feed
   (no cable needed)**; for another program, such as Discord, choose a cable's **Input** end.
6. **Theme** at the bottom of the left menu switches between **Original** (the default) and **Midnight Iris**.
   It changes the colours immediately and remembers your choice on this computer. Audio keeps running.

> **Careful:** never give two jobs the same cable. You'd get feedback or doubled sound.

### Guided audio setup
**Settings → Audio → Audio capture → Guided audio setup...** sets where you listen (A1), the Windows audio catch-all
and the App capture device in one window. Its choices take effect the next time MixDirector starts. The picture and
each choice are explained in [Step 2](#step-2-run-guided-audio-setup). Its **Capture Windows audio** list offers only
virtual cables; to use a spare real output as the catch-all, choose it in **Settings → Audio** instead.

### Linking a cable to another program
**Discord** (the same idea works for Teams, Zoom, Google Meet in a browser…):
1. In MixDirector, click an output you don't use for listening, for example **B2**. Under **PLAYS TO** choose
   **CABLE Input** (or CABLE-A Input…). Rename it "Discord" by clicking its name.
2. Route your microphone (and anything else your friends should hear) to that output with its button on each channel.
3. In Discord: **User Settings → Voice & Video → Input Device → CABLE Output** (the same cable's other end).
4. To hear Discord, leave Discord's **Output Device** on your headphones, or give Discord its own channel in
   MixDirector (add it as an application, [section 3](#capturing-apps-browser-vlc-games)).

> **Tip:** turn off Discord's own noise suppression and echo cancellation if MixDirector's
> [mic processing](#channel-settings-the-details-panel) already does that job. Two noise filters in a row make a voice
> sound thin.

**OBS with a cable** (if you don't use the OBS feed): set an output's **PLAYS TO** to a cable's Input, then in OBS add
**Audio Input Capture** with the cable's **Output** end.

> **Careful: don't route a mix back into itself.** If a program records **CABLE Output** and you also add **CABLE
> Output** as a MixDirector input that goes to the same output, you get feedback. MixDirector silences a
> **Device Loopback**, **Windows Audio** or app channel that would feed itself, and says so. It can't see a loop through a
> cable's **Output** end: check that one yourself.

---

## 3. Basic control: inputs, apps and labels

### The window

![The mixer in Full view](images/manual/manual-mixer-full.png)

1. **The pages:** **Mixer** (Ctrl+1), **Control Deck** (Ctrl+2), **Camera** (Ctrl+4) and **Settings** (Ctrl+3).
2. **Audio status:** green while audio runs, amber when something needs a look. Click it to go to the problem. "clock
   A1" names the output whose timing drives the mixer.
3. **Restart audio** reopens every device if sound ever stalls. Your settings stay.
4. **View: Full / Deck.** Full (shown) has every channel as a card with its source and routing, and a details panel.
   Deck is compact ([below](#deck-view)).
5. **+ Add input** (Ctrl+N) adds a channel ([Adding an input](#adding-an-input)).
6. **The channel's name.** Click it to rename the channel ([Labels](#labels-naming-channels)).
7. **Its source:** what the channel captures (here a microphone; "App" for a program).
8. **Routing buttons A1 A2 A3 B1 B2:** lit means "this channel plays to that output"
   ([Routing](#routing-which-channel-goes-where)).
9. **Fader and level.** The bars beside the fader are the meters.
10. **MUTE** and **SOLO**.
11. **An output card.** Outputs are on the right, inputs on the left. Hover over a shortened device name to read it in full.
12. **Mix · N:** this output's own mix of the N channels sent to it ([sends](#each-outputs-own-mix-sends)). The
    **Clock** chip beside it marks the master clock.
13. **2 hidden** (hidden channels, [Arranging](#arranging-hiding-and-deleting)), **Manage channels** and **Float
    faders** ([Floating windows](#floating-windows)).

Click a card's background or its ⚙ to open its **details panel** on the right
([Channel settings](#channel-settings-the-details-panel)).

### Deck view
Deck is a compact, fixed-size window with eight big faders per page: handy beside a game or OBS.

![The mixer in Deck view](images/manual/manual-mixer-deck.png)

1. **View: Full / Deck** switches back.
2. **Outputs** shows or hides the output faders on the right.
3. **Routing buttons**, stacked beside each fader.
4. **MUTE** and **SOLO**.

> **Tip:** Deck view is made for a small window or a touch screen. For anything you set once (sources, EQ, mic
> processing), use Full view.

### Adding an input
**+ Add input** (Ctrl+N) adds a new channel at the end of the inputs and opens the source picker for it. Cancel leaves
the channel empty: its source line then says **Choose a source…**, and clicking it opens the picker again. To change
what any channel captures, open its details (its **⚙**) and press **Change source…** under **SOURCE**, or
right-click the card → **Choose source…**. The source picker opens:

![The source picker](images/manual/manual-source-picker.png)

1. **Search:** type part of a name ("chrome", "vlc", "usb").
2. **Categories:**

   | Category | What it is | Example |
   |---|---|---|
   | **Applications** | One program's sound | Chrome, Brave, Edge, Firefox, VLC, Spotify, a game, Discord |
   | **Microphones / Inputs** | Recording devices | USB mic, audio interface, capture card, a cable's Output end |
   | **Windows Audio** | Everything Windows plays that has no channel of its own | System sounds, apps you didn't add |
   | **Device Loopback** | What a playback device is playing | Sound going to a second monitor's speakers |
   | **All** | All of the above | |

3. **Programs that are open now**, playing or not. Pick one to see what will happen, in the box below the list.
4. **A program that isn't running** (marked ⚠) is listed because a channel already uses it (here a hidden one). That channel
   picks it up when it next plays. To add another closed program, start it first.
5. **Use this source** adds it. Nothing changes until you press it.

### Capturing apps: browser, VLC, games
The steps are in [Step 6](#step-6-put-one-app-on-its-own-fader). MixDirector moves the app's sound to the **App
capture device** and brings it into its own channel, where you set its level, mute it, route it and EQ it like any
input.

> **Note: set an App capture device first** (Settings → Audio → Audio capture). Without one, an app channel is in
> **volume mode**: its fader sets the app's Windows volume, but routing and EQ don't apply. The details panel says so.

Good to know:
- **One app feeds one channel.** An app already on another channel is shown as "Already on the channel…".
- **Browsers:** the whole browser is one app (all its tabs). To separate music from a video call, use two different
  browsers, for example YouTube in Brave and the call in Chrome.
- **Games and everything else:** you don't have to add every program. Whatever has no channel of its own goes to the
  **Windows audio** channel (the catch-all).
- On exit MixDirector gives every app back to Windows' normal output. An app that isn't playing at that moment is given back
  the next time it plays while MixDirector exits ([if it stays silent](#9-when-something-is-wrong)).

> **Tip:** an app that is closed to the tray may be missing from the list. Open its window or press play, then open the
> source picker again.

### Microphones and multichannel interfaces
Add a microphone from **Microphones / Inputs**. For an interface with several inputs (a mixer's USB output, an 8-channel
interface), add one input per channel and set each one's **Channel** in its details
([SOURCE](#channel-settings-the-details-panel)): one channel (centred) or a stereo pair. A strip named after its
source gets " · Ch N" added.

### Labels: naming channels
Click a channel's or an output's name on its card, or the name at the top of its details, and type
([Step 7](#step-7-name-your-channels)). Names show everywhere: routing buttons' tooltips, the details panel, the
Control Deck.

> **Tip:** name channels by what they *are* ("Music", "Friends"), not by the device ("Realtek", "CABLE-A"). The
> device is shown under the name anyway.

### Fader, mute, solo and meters
- **Fader:** drag, use the mouse wheel (±1 dB; Ctrl+wheel ±0.1 dB), the **−/+** buttons (hold to repeat), or the
  arrow keys when it has focus. **Double-click** the fader for 0 dB. **Double-click the dB value** to type a level
  ("-6", "-inf"); Enter sets it, Esc keeps the old one.
- **MUTE** silences the channel everywhere. **SOLO** (inputs) lets you hear only the soloed channels; a soloed card has a
  yellow outline.
- **Meters** show left and right with a peak-hold mark. The light on top turns red when a side reaches 0 dB (clipping):
  lower that channel or its source, then click the light to clear it. A green dot beside the name lights while there
  is sound.
- With a card focused: **M** mutes, **S** solos.

> **Tip:** the meters run from −60 dB at the bottom to +6 dB at the top. They start turning yellow at about −14 dB,
> are yellow at about −5 dB and red from about 0 dB. Aim for speech high in the green, touching yellow on loud words
> ([Step 8](#step-8-check-your-levels)). If a clip light turns red, turn the *source* down (the mic gain, the app's
> own volume) before you turn the fader down.

### Arranging, hiding and deleting
- **Drag** a card by the grip at its top (or its background) onto another card to move it; Esc cancels the drag.
  Right-click → **Move left / Move right**, or Ctrl+Shift+←/→, moves one step. **Reset order** (shown once the order
  differs) puts everything back.
- **Ctrl+Z** or **Undo** on the notice at the bottom takes back the last layout change (up to 20).
- **Hide channel** (right-click or details): the channel keeps playing but leaves the mixer. Restore it in
  **Settings → Channels → Hidden channels**.
- **Delete channel…** asks first, then removes the channel and its settings.

---

## 4. Outputs, routing and channel settings

### Outputs
MixDirector has five outputs. By habit:

| Output | Usually |
|---|---|
| **A1** | Your speakers or headphones (what you listen to) |
| **A2**, **A3** | Other real devices: a second pair of headphones, room speakers |
| **B1**, **B2** | Other programs: Discord through a cable, OBS through the OBS feed |

Set each one in **Settings → Audio → Outputs**, or click an output card and choose under **PLAYS TO**:

![An output's details](images/manual/manual-output-mix.png)

1. **PLAYS TO:** a playback device (speakers, headphones, a cable's Input end), **OBS feed (no cable needed)**
   ([below](#the-obs-feed-output)), or nothing (channels sent there are silent).
2. **MIX:** every channel routed to this output, each with its own level ([sends](#each-outputs-own-mix-sends)).
3. **Mix · N** on the card opens the same list.
4. **EQUALIZER** for the whole output.
5. **Hide output**: it keeps playing but leaves the mixer.

The **Clock** chip marks the *master clock*: the first working output (A1 first) whose timing drives the whole mixer.

> **Tip:** keep **A1** on a device that is always there (your built-in speakers or a headset you never unplug). If the
> clock device disappears, the next working output takes over.

### Routing: which channel goes where
Every input card has **A1 A2 A3 B1 B2** buttons. Lit means "this channel plays to that output". A channel can go to
any number of outputs. The details panel's **SEND TO** section shows the same switches with each output's name and
device.

A typical streaming setup (A1 headphones, B1 the stream on the OBS feed, B2 Discord through a cable):

| Channel | A1 (Headphones) | B1 (Stream: OBS feed) | B2 (Discord) |
|---|---|---|---|
| Mic | – (don't hear yourself) | ✓ | ✓ |
| Game (Windows audio) | ✓ | ✓ | – |
| Music (Spotify) | ✓ | ✓ | – |
| Discord (app) | ✓ | ✓ | – (never send Discord back to Discord) |
| Browser (Brave) | ✓ | – (keep it off stream) | – |

> **Careful:** never route a chat app's channel to the output that feeds that same chat app. Your friends would hear
> themselves with a delay.

### Each output's own mix (sends)
An output's **Mix · N** button (or **MIX** in its details) lists every channel routed to it, each with its own slider.
That level applies after the channel's own fader and only in this output: for example music at full level in your
headphones but −8 dB on stream. **0 dB** is full level; double-click a slider to reset it, or **Reset all to 0 dB**.
A route button with a small light dot has a send that isn't 0 dB; its tooltip shows the level. The picture in
[Step 11](#step-11-send-your-mix-to-obs-no-cable) shows one ([4] and [5]).

### The OBS feed output
An output set to **OBS feed (no cable needed)** sends its mix to OBS on this PC without a cable. The steps and the
picture are in [Step 11](#step-11-send-your-mix-to-obs-no-cable). **Add to OBS** needs OBS control
([Step 10](#step-10-connect-mixdirector-to-obs)); it adds a Media Source called **MixDirector** and the output's name
(for example **MixDirector B1**) to every scene, or re-points one that is already there (also one an earlier version
named **MixDeck B1**: it keeps that name). Without OBS control, add a
**Media Source** in OBS by hand: untick **Local File**, paste the address shown under the button as **Input**, type
`wav` as **Input Format** and untick **Close file when inactive**.

Know this:
- OBS hears it about a tenth of a second late; with a camera, set a small **Sync Offset** in OBS's Advanced Audio
  Properties if lips and voice drift.
- It works for OBS on this PC only. Discord and other chat apps still need a cable.
- An output plays either to a device or to OBS. To hear the stream mix yourself, route the same channels to A1 too.
- The details say **OBS is playing this output.** while OBS reads it, and "Nothing is reading this output yet." when it
  doesn't.

> **Careful:** turn off OBS's own **Desktop Audio** and **Mic/Aux** for anything already in this mix, or it's
> recorded twice (an echo on your stream). See [Step 12](#step-12-stop-double-audio-in-obs).

### Channel settings (the details panel)
Click a card's background or its ⚙ to open its details. Selecting a channel never changes the sound.

![An input channel's details](images/manual/manual-channel-mic.png)

1. **SOURCE.** What the channel captures. **Change source…** opens the source picker.
2. **Channel** picks one channel or a pair of a multichannel device (**Both (default)** for a normal stereo device).
3. **SEND TO.** The routing switches, as on the card, with each output's name and device.
4. **Mic mode (noise gate and compressor):** turn it on for a voice. It adds the two switches below; each starts off.
5. **Noise gate:** closes the channel when you're not talking, so keyboard and fan noise stay out. **Threshold**
   (double-click: −45 dB) is the level the voice must reach; the light shows when the gate is open.
6. **Compressor:** evens out loud and quiet speech. **Threshold** (double-click: −18 dB) is where it starts working,
   **Ratio** (double-click: 3:1) how hard it works, **Make-up** (double-click: 0 dB) adds back level. The bar shows
   how much it's turning you down (0–20 dB).
7. **EQUALIZER.** **Low**, **Mid**, **High**. Turn Low down to remove rumble or boom, High up for a bit of clarity.

Further down: **PAN** (left ⟷ right; double-click to centre) and **VISIBILITY** (**Hide channel**, **Delete
channel…**, which asks first).

> **Tip: setting the noise gate.** Stay quiet and raise **Threshold** until the gate light stays off with only
> background noise. Then talk softly: every word should still open it. If the ends of words get cut, lower it a little.

> **Tip: setting the compressor.** Start at −18 dB and 3:1, talk normally, then raise **Make-up** until the meter sits
> where it did before. Small EQ moves (±3 dB) go a long way.

---

## 5. Control Deck and OBS

The Control Deck is a set of pages of buttons, like a Stream Deck on screen: switch OBS scenes, start the stream,
mute an output, move a camera, or run several of those in a row.

![The Control Deck in use](images/manual/manual-deck-use.png)

1. **Use buttons** (clicking a button runs it) and **Edit buttons** (clicking opens its settings; nothing is pressed).
2. **The page bar:** **‹ ›** and the list switch pages; **+ Add page**, **Page settings**, **Delete page** and
   **Float deck** ([Pages](#pages)).
3. **A live OBS button:** **Go live** is red and says "ON AIR" while you stream.
4. **A scene button:** blue and "PROGRAM" while its scene is live in OBS.
5. **The status line** reports the OBS link and every press.

### Use and Edit
Always set buttons up in **Edit buttons**: there a click opens the button instead of pressing it.

![The Control Deck in Edit](images/manual/manual-deck-edit.png)

1. **Edit buttons** is on: a banner explains what you can do, and every button shows a pencil.
2. **+ Add page** adds a page (up to 20).
3. **Page settings** names the page and sets its grid.
4. **Float deck** opens the deck in its own window.
5. **Click a button** to edit it, or **drag** it onto another slot to swap them.
6. **An empty slot** (+): click it to add a button there.

### Pages
- **‹ ›** switch pages. **+ Add page** adds one (up to 20).
- **Page settings** changes the current page.

  ![Page settings](images/manual/manual-page-settings.png)

  1. **Page name** can be up to 60 characters long.
  2. Choose **Grid columns** (1–8) and **Grid rows** (1–5). To shrink the grid, move or clear any buttons that would fall outside it.
  3. **Save page** applies the changes.

- **← Move page / Move page →** (in Edit) change the page order; buttons go with their page.
- **Delete page** asks first.
- **Float deck** opens the deck in its own window, which you can move to a second screen.

  ![The floating deck](images/manual/manual-floating-deck.png)

  1. **Always on top** keeps the deck above other windows.
  2. **Fullscreen (F11)** fills the screen. Press F11 again to return to the window.
  3. **Close floating window** closes just this window.

> **Tip: a good page plan.** **OBS** (stream, record, main scenes), **Cameras** (one page per show or camera set),
> **Audio** (mutes). Fewer, well-named pages beat many half-full ones.

### Buttons
In **Edit buttons**, click a slot. The editor, **Set up a button**, opens. Its picture and fields are explained in
[Step 13](#step-13-build-a-page-of-scene-buttons). Also good to know:
- **Choose a button** moves to another slot without closing the editor.
- **What should it do?** picks the action ([Actions](#actions)); the fields under it change with the action.
- **OBS scene:** pick the scene from the list, or type its exact name in the box below it.
- **Appearance (optional):** **Short icon text** (up to 8 characters; it shows when **Choose icon...** is set to **No visual icon**),
  background and text colour.
- **Save buttons** saves; **Cancel** throws the changes away. **Clear this button** (under **Appearance (optional)**)
  empties the slot.

### Icons

![The icon picker, searching "brand"](images/manual/manual-icon-picker.png)

1. **Search** by name or action ("record", "camera"). Search **brand** to see the logos.
2. **Click an icon** to choose it. There are outline icons (camera, mic, record, stop, play, scene…) and filled brand
   logos: YouTube, Rumble, Twitch, Kick, Facebook, Instagram, TikTok, X, Threads, Bluesky, Reddit, Discord, WhatsApp,
   Telegram, Patreon, OBS Studio, Streamlabs, Zoom, Spotify, VLC, Steam, Brave, Chrome, Firefox, Opera.
3. **BUTTON PREVIEW** shows the button as it will look.
4. **Use icon** puts it on the button (it's saved when you press **Save buttons** in the editor).

> **Note:** there is no Microsoft Edge logo. Use **Globe** for Edge or any browser.

### Actions

| Action | What it does |
|---|---|
| **OBS scene (Program or Preview)** | Switches OBS to a scene |
| **OBS Cut, streaming or recording** | Cut (Preview → Program), start/stop streaming, start/stop/pause/resume recording |
| **Mute / unmute an output** | Toggles an output's mute |
| **Select a camera** | Makes a camera the selected one on the Camera page |
| **Recall a camera preset** | Moves a camera to preset 1–4 |
| **Set camera AI tracking** / **Set camera framing** / **Wake / sleep a camera** | Camera features ([section 6](#6-cameras)) |
| **Press a Companion button** | See [section 8](#8-bitfocus-companion) |
| **Run a short macro** | Up to four of the above, in order |

**Macros** run their steps in order, once, for example *Recall camera 2 preset 3*, then *OBS scene "Cam 2"*. A macro
stops at the first step that fails and says which one.

Arranging in **Edit buttons**: drag a button onto another slot to swap them; hold **Ctrl** while dragging onto an empty slot
to copy; drop it on **‹ ›** to move it to another page. Right-click a button for **Edit…**, **Move to page**, **Duplicate** and
**Clear button**. **Ctrl+Z** undoes a move or clear. **Reset order** puts the page back the way its buttons were set up.

A button that needs something switched off (OBS control, Companion) is dimmed, and its tooltip says what to switch on.

> **Tip:** to make several similar buttons (one per scene), set one up, then right-click → **Duplicate** and change
> only the scene and the name.

### Connecting OBS with WebSocket
Do this once. The steps in OBS and in **Settings → Integrations → OBS**, with a picture, are in
[Step 10](#step-10-connect-mixdirector-to-obs).

- **OBS on another PC:** type that PC's address as **OBS computer address** (OBS's **Show Connect Info** shows it) and
  allow OBS through that PC's firewall.
- When the link works, OBS buttons light up with what OBS reports, and the button editor's OBS scene list shows your
  scenes.

> **Note:** the password is encrypted for your Windows account. It is never saved in the settings file or in backups,
> so after restoring a backup on another PC, type it again.

> **Tip:** if the status doesn't say connected, check that OBS is open, that the port matches, and paste the password
> again: a space copied at the end is a different password.

### OBS buttons
- **OBS scene:** pick the scene from the list (or type its exact name), then **Put it on**:
  - **Program**: the scene goes live at once. Use this unless you work in Studio Mode.
  - **Preview**: the scene goes to OBS's Preview, and a **Cut** button puts it live. Needs **Studio Mode** on in OBS;
    otherwise the button says "Studio Mode off".
- **OBS Cut, streaming or recording:** one button per command: **Cut Preview to Program (Studio Mode)**, **Start streaming**, **Stop streaming**,
  **Start recording**, **Stop recording**, **Pause recording**, **Resume recording**.
- **Live colours:** the scene on Program turns blue ("PROGRAM"), a Preview button turns green while its scene is on
  Preview ("PREVIEW"), Start streaming turns red while you're live ("ON AIR"), recording shows "REC" / "PAUSED".

> **Careful: each press is sent once.** If MixDirector can't confirm it (OBS closed, network dropped), it says so and
> never repeats it by itself. Look at OBS before pressing again: a repeated Start streaming is harmless, a repeated
> Cut is not.

### Best practices for naming OBS scenes
Buttons find a scene by its **exact** name. A scene renamed in OBS breaks every button that uses it (pressing one
then reports "that scene no longer exists"), so name scenes well once and leave them alone.

1. **One spelling, one style.** Pick a style and keep it: `Cam - Huddly IQ`, `Cam - Huddly GO 1`, `Cam - Huddly GO 2`.
   Names are matched letter for letter, capitals included: `HUDDLY_GO1` and `Huddly_GO1` are different scenes.
2. **Group with a prefix.** `Cam - …` for single cameras, `Game - …` for game layouts, `Show - …` for intros, breaks
   and endings (`Show - Starting soon`, `Show - BRB`, `Show - Ending`). OBS sorts nothing for you; prefixes keep
   related scenes together in OBS's list and in MixDirector's scene list.
3. **Say what's on screen, not where it is in the list.** `Game - Board + 2 cams` is clear in six months; `Scene 3`
   and `Untitled` are not.
4. **No look-alikes.** Avoid two names that differ only in a trailing space, a 0 vs O, or `_` vs `-`.
5. **Keep it short.** Under about 30 characters stays readable in OBS's docks and in the scene list. The button's
   own name can be shorter still ("Huddly IQ" for `Cam - Huddly IQ`).
6. **Don't reuse a name for a different look.** If a layout changes a lot, make a new scene and update the buttons;
   people pressing "Board only" expect the board only.
7. **Rename in one go.** If you must rename, rename the scene in OBS, then open each button that used it (the scene
   list shows the new name) and save.

> **Tip:** put the camera's name or its tab in each camera's scene name: `Huddly IQ`, `Huddly IQ wide` or
> `Cam - Huddly IQ` for the camera named "Huddly IQ", or `Cam 2 Huddly` for the tab Cam 2. The camera buttons then find
> the scene for you ([Camera buttons and OBS](#camera-buttons-and-obs)): a scene named exactly like the camera first,
> then the one that starts with its name, then the one that has it anywhere. When two scenes fit equally, pick the
> scene from the list yourself.

### Pressing buttons safely during a show
See [Step 14](#step-14-use-the-deck-safely-during-a-show). In short: test before you go live, stay in **Use buttons**
during the show, keep **Stop streaming** away from the scene buttons, and read the status line under the deck if a
button didn't seem to work.

---

## 6. Cameras

### Supported cameras
- **OBSBOT Tiny SE** over USB (pan, tilt, zoom, AI tracking, wake/sleep, exposure). MixDirector controls it directly;
  OBSBOT Center isn't needed.
- **Huddly IQ** (digital pan/tilt/zoom, Genius Framing, exposure, anti-flicker) and **Huddly GO** (digital
  pan/tilt/zoom, anti-flicker), over USB. No Huddly software is needed.
- Other USB cameras with standard pan/tilt/zoom controls.

### The Camera page

![The Camera page in Full view](images/manual/manual-camera-full.png)

1. **The camera tabs**, **Cam 1** to **Cam 4**, with each tab's camera and a dot that's green when it's connected.
2. **Cams 5–8** shows the other four tabs (**Cams 1–4** switches back).
3. **Cam edit** names the cameras and moves them between tabs ([below](#putting-cameras-on-tabs)).
4. **Name**, **Change camera** and **Remove from tab** for the selected tab.
5. **Pan and tilt:** hold an arrow to move, let go to stop. The centre button re-centres the camera.
6. **Speed** sets how fast held moves go.
7. **Zoom:** hold the zoom buttons or drag the slider. **Widest** zooms all the way out; **Tightest** all the way in.
8. **A preset:** tap to go there; hold it 2 seconds to save the current position.
9. **Save** stores the current position in that preset without the long press.
10. **Wake** and **Sleep** (OBSBOT).

Further down: **Camera buttons** ([below](#camera-buttons-and-obs)) and the camera's own picture controls.

### Putting cameras on tabs
1. Click an empty tab, then **Find cameras**, pick the camera and press **Use for Cam N**. The pictures are in
   [Step 16](#step-16-put-a-camera-on-a-tab). The tab remembers the camera itself, so it finds it again after a restart
   or on another USB port.
2. **Cam edit** (in Deck view, the pencil beside the bank button) shows all eight tabs as cards:

   ![Cam edit](images/manual/manual-cam-edit.png)

   1. **Click a camera's name** to rename it (Enter keeps it).
   2. **‹ ›** move a camera to the tab before or after, swapping with the camera there.
   3. Or **drag a card** onto another tab to swap the two (Ctrl+Shift+arrows with the keyboard).
   4. **Empty** tabs can take a camera dragged onto them.
   5. **Save** applies it; **Cancel** changes nothing.

   A camera takes its presets, its camera buttons and the Control Deck buttons that use it along to its new tab.
3. **Remove from tab** clears that tab's presets and name; its Control Deck buttons stay.

> **Tip:** name tabs after where the camera points ("Pulpit", "Stage", "Desk"), not after the model. When you swap a
> camera later, the name still makes sense.

### Moving the camera
- **Pan and tilt:** hold an arrow to move, let go to stop (also the keyboard arrows, once you have clicked one of
  the arrows on the page).
- **Huddly cameras zoom digitally:** zoom in first, then pan and tilt; at full width there is nothing to pan.

> **Note:** the camera stops by itself if MixDirector loses contact, so a camera can't be left moving.

### Deck view
The Camera page in Deck view puts everything in big buttons, for a small window or a touch screen:

![The Camera page in Deck view, Huddly IQ selected](images/manual/manual-camera-deck.png)

1. **The camera tabs.**
2. **Cam edit** (the pencil).
3. **Pan and tilt**, with re-centre in the middle.
4. **Zoom in**, **Zoom out** and **Widest**.
5. **Auto frame** (Huddly IQ, where other cameras have **Tightest**): lit while the camera frames by itself. Tap it to
   switch between speaker framing (it follows the person talking) and no framing. **Group** framing (keeps everyone
   in the picture) is in Full view under **Genius Framing**.
6. **The four presets:** tap to recall, hold 2 seconds to save.
7. **The two camera buttons** ([below](#camera-buttons-and-obs)); the pencil edits one.

### Presets
Four per camera. Move the camera where you want it, then **hold** a preset for 2 seconds: it saves ("Saved"). A tap
recalls it. Full view also has **Save** buttons and **Rename presets**.

> **Tip:** save preset 1 as your widest safe shot on every camera. When something goes wrong mid-show, one tap gets
> you a usable picture.

### Camera-specific controls (Full view)
Only what the selected camera supports is shown:
- **OBSBOT:** AI tracking (No tracking, Normal, Upper body, Close-up, Group), exposure Auto/Manual, wake/sleep.
- **Huddly IQ:** Genius Framing Off / Speaker / Group, exposure Auto/Manual, anti-flicker 50/60 Hz.
- **Huddly GO:** anti-flicker 50/60 Hz.
- **Other USB cameras:** exposure Auto/Manual, when the camera offers it.

> **Tip:** set anti-flicker to your mains frequency (60 Hz in North America, 50 Hz in most other places) if lights
> flicker or roll in the picture.

### Camera buttons and OBS
Each camera has two buttons on its page, under the presets: one tap to put that camera on screen. With OBS control on
([Step 10](#step-10-connect-mixdirector-to-obs)), press **Add** on an empty one or **Edit** on a set one (in Deck
view: **Add button**, and the pencil): the editor opens already filled in. The picture and its markers are in
[Step 19](#step-19-camera-buttons-and-obs-scenes-together). Any other action works too, for example a macro: recall
preset 1, then switch to the camera's scene.

Editing a camera button that is also on another deck page changes it there too.

### Camera actions on the Control Deck
Any deck button can **Select a camera**, **Recall a camera preset**, **Set camera AI tracking**, **Set camera framing**
or **Wake / sleep a camera**, also inside a macro. Buttons follow the camera, not the tab: after Cam edit moves a
camera, its buttons still drive it.

---

## 7. Niche settings

### Desktop theme
Open **Settings** and look below **Health & diagnostics** in the left menu. Scroll down in that menu on a
small screen. Under **Theme**, choose **Original** for charcoal and teal or **Midnight Iris** for navy and
violet. You can switch back at any time. The choice stays on this computer when you export a mixer backup.

### Channels
**Settings → Channels → Manage channels...** (or **Manage channels** on the Mixer) selects many inputs and outputs at
once to hide, show or delete them together:

![Manage channels](images/manual/manual-manage-channels.png)

1. Search by name or source and use the list on the right to filter by channel type.
2. Tick individual channels or use **Select all shown**. **Clear selection** removes the ticks.
3. **Hide selected** and **Show selected** change which cards appear on the mixer. Hidden channels keep playing.
4. **Delete selected inputs** removes inputs. Check the selection before confirming.
5. **Done** closes the window.

**Hidden channels** (Settings → Channels) lists what's hidden, with **Show** for each and **Delete…** for inputs. Hidden channels
keep playing.

### Devices
- **Settings → Audio → Refresh device list** after plugging in a device. A device that comes back is found again by
  its name.
- **Restart audio** (top bar, tray menu, or Settings → Health & diagnostics → Advanced: performance and troubleshooting)
  reopens every output and input. Settings stay; about a third of a second of silence.

### Warnings
A yellow banner shows the first audio problem: **Show me** jumps to it. Unplugged a device on purpose? **Mute warning**
hides it until the device comes back or the channel changes. **Settings → Health & diagnostics → Advanced:
performance and troubleshooting → Show muted warnings again** (there only while a warning is muted) brings them all back.

### Floating windows
- **Float faders** (Mixer toolbar): the faders in their own resizable window.
- **Float deck** (Control Deck): the deck in its own window.
- **Float monitor** (Settings → Health & diagnostics → Advanced): the performance monitor in its own window.

Each can stay **always on top**; **F11** makes it full screen and Esc or F11 returns. Closing one never stops
MixDirector.

### Backup and restore

![Settings → Backup & restore](images/manual/manual-settings-backup.png)

1. **Export backup…** saves everything (channels, routing, deck, cameras) to one file.
2. **Import backup…** checks the file and applies it the next time MixDirector starts (exit from the tray and start
   it again). Until then **Cancel pending restore** calls it off.

> **Note:** the OBS WebSocket password is not in backups. Enter it again after restoring on another PC. If a backup connects to OBS on another computer that this PC doesn't use yet, OBS control stays off after the
> restore until you have checked the address and turned it on.

> **Tip:** export a backup before a big change (a new PC, a reinstall, a show with a new layout). Restoring takes one
> restart.

### Health and diagnostics

![Settings → Health & diagnostics](images/manual/manual-settings-health.png)

1. **Review deployment** checks the saved device choices against this PC (useful after moving to a new PC).
   **Export support bundle...** saves an anonymised ZIP (routing, numeric counters, recent recovery events; no names,
   addresses, logs or passwords). Nothing is uploaded.
2. **Copy diagnostics** copies a summary for support: versions, states, device and camera names, and
   network addresses. No passwords. Read it before you post it publicly.
3. **Run checks** looks at the audio engine, the Companion connection and Huddly cameras. For OBS, look at the status line
   in **Settings → Integrations → OBS**; for other cameras, at the **Camera** page.
4. **Each check** says what it found and, if something needs a look, what to do. Checks only look: nothing is pressed,
   moved or changed.

Under **Advanced: performance and troubleshooting**:
- **Performance monitor** → **Show live stats and reports**: CPU, memory and audio timing; label runs and export CSV
  or JSON to compare PCs.
- **Logs and settings → Open folder**: `error.log` (problems and recovery steps) and `stats.log` (audio timing).

### Windows startup
See [First start](#first-start).

---

## 8. Bitfocus Companion

MixDirector can press buttons in Bitfocus Companion (a separate, free program for controlling production gear) and
show their live colours: **Settings → Integrations → Companion connection** and the deck action **Press a Companion
button**. OBS, cameras and audio don't need Companion: MixDirector controls them directly.

---

## 9. When something is wrong

| Problem | Try |
|---|---|
| No sound at all | Is **A1** set to your speakers? Is Windows' default output the catch-all cable while MixDirector runs (it should be)? Press **Restart audio**. |
| No sound after closing MixDirector | Exit it from the tray (not by ending the task), so it can give Windows its default output back. Otherwise set Windows' output to your speakers. If Windows shows your speakers muted, unmute them (or start MixDirector once: it unmutes them). |
| One app is silent after closing MixDirector | That app wasn't playing when MixDirector exited, so Windows still sends it to the app capture device. Start MixDirector, play something in the app, then exit again. Or reset it in Windows: **Settings → System → Sound → Volume mixer** (Windows 10: **App volume and device preferences**) and set the app's output to **Default**. |
| An app isn't captured | Set an **App capture device**; play something in the app; it may be on another channel already. |
| Robotic or wrong-pitch sound through a cable | Match the cable's sample rate on both ends ([Configuring a cable](#configuring-a-cable)). |
| Echo or feedback | A mix is going back into itself: check what's routed to the output a program records. |
| Doubled sound in OBS | Turn off OBS's Desktop Audio / Mic for sources already in the OBS feed mix. |
| OBS buttons dimmed | Turn on **Control OBS** (Settings → Integrations → OBS) and check the password. |
| "That scene no longer exists" | The OBS scene was renamed: pick it again in the button editor. |
| Preview / Cut do nothing | Turn on **Studio Mode** in OBS, or set the scene buttons to **Program**. |
| A Huddly camera "not connected" | Reconnect its USB cable. |
| The OBSBOT doesn't move | Reconnect its USB cable. MixDirector controls the OBSBOT Tiny SE over USB by itself; OBSBOT Center isn't needed. |
| **Add to OBS** says OBS control is off, or OBS is not connected | Connect OBS first ([Step 10](#step-10-connect-mixdirector-to-obs)), with OBS open. |
| A new channel is silent and says **Choose a source…** | It has no source yet: click **Choose a source…** and pick one ([Adding an input](#adding-an-input)). |

For anything else: **Settings → Health & diagnostics → Run checks**, then **Copy diagnostics** for support.

---

## 10. Keyboard shortcuts

Shortcuts never fire while you type in a text box.

| Keys | Does |
|---|---|
| Ctrl+1 / 2 / 3 / 4 | Mixer / Control Deck / Settings / Camera |
| Ctrl+N | Add input |
| Ctrl+Z | Undo the last layout change |
| Esc | Close the details panel; cancel a drag |
| M / S | Mute / solo the focused channel |
| Ctrl+Shift+← / → | Move the focused channel, deck button or camera tab one place |
| Arrow keys (focused fader) | ±0.5 dB; PgUp/PgDn ±3 dB |
| Arrow keys (Camera page, after clicking an arrow) | Pan and tilt while held |
| F11 | Full screen for a floating window |

