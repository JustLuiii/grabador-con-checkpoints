<img src="capturas/icono.png" alt="Checkpoint icon: a flag planted on a progress bar" width="96" align="right">

# Checkpoint

**English** · [Español](README.md)

Record your screen, your camera or both on Windows, and **mark the important
moments while you record** with a keyboard shortcut, without stopping the
recording. Afterwards, the player takes you straight to each moment, turns
what was said into text (on your own computer) and lets you export summaries,
transcripts and clips.

Made for meetings, classes, demos and support: instead of watching an hour of
video again to find "the part where they explained X", you jump straight
there.

| Player with subtitles and markers | Transcript and checkpoints |
|---|---|
| ![Player with subtitles and a checkpoint marker on the progress bar](capturas/en/reproductor.png) | ![Checkpoint list with a thumbnail and a transcript synced with the video](capturas/en/transcripcion.png) |
| **Record** | **Search by what was said** |
| ![Recording options: screen, camera, microphone and quality](capturas/en/grabar.png) | ![Search in My recordings finding phrases spoken in the videos](capturas/en/biblioteca.png) |

## Download

**[⬇ Download the latest version](../../releases/latest)** (file
`Checkpoint-Setup-<version>.exe`, ~105 MB).

Requirements: **64-bit Windows 10 or 11**.

## Install

1. Open the downloaded file and choose **English** (or Español) as the
   language. The app starts in the language you choose, and you can change
   it later in ⚙.
2. Since the app is not digitally signed yet, Windows may show **"Windows
   protected your PC"**. Click **"More info"** and then **"Run anyway"**.
3. Choose the install folder (or keep the suggested one) and finish.
   If you already had an earlier version (it used to be called **"Grabador
   con Checkpoints"**), the new one replaces it and your recordings,
   checkpoints and settings are kept. If you later see both in **Windows
   Settings → Apps**, uninstall the one with the old name: it does not delete
   your recordings.
4. Open it from the shortcut on the **desktop** or in the **Start menu**.

Some antivirus programs check unsigned apps more carefully. If yours shows a
warning, tell whoever shared the app with you.

## How to use it

### 1. Record

In the **Record** tab you choose what to record (screen, camera or both),
whether to record your microphone, and the quality. When you click **"Start
recording"** you choose which screen or which window to record (for example,
just the Teams window). The app **does not show up in the video**, and a small
**floating panel** lets you pause, stop and mark moments.

If you picked the wrong screen or want to show something else, click **"⇄
Switch screen or window"** (or **⇄** on the floating panel): the recording
keeps going without a cut.

### 2. Mark moments (checkpoints)

While recording, even if the app is minimized:

| Shortcut | What it does |
|---|---|
| `Ctrl+Shift+M` | Opens a form to give the moment a title, description and tags |
| `Ctrl+Alt+M` | Marks the moment instantly, without opening anything (you add the title later) |

The moment is saved when you press the shortcut, not when you finish typing.
You can change the shortcuts in ⚙.

### Show the app while sharing your screen

So that it never shows up in your recordings, the app is also hidden when you
share your screen in Discord, Teams or OBS. If you want to show it to someone,
click **📺** (top right) to turn on **presentation mode**. While it is on you
will see a warning: if you record your whole screen, the app will also show
up in the video. When you close and reopen the app, it is hidden again.

### 3. Play

The **Play** tab lists all your recordings, with a search box for names, tags,
checkpoints and **what was said**. Use **📌** to pin the ones you use most to
the top, and **drag** them to put them in any order. When you open a video:

- Checkpoints show up as **markers on the progress bar** (like on YouTube),
  with their title and a thumbnail.
- You jump from one checkpoint to the next with `Ctrl+→` / `Ctrl+←`.
- You have **subtitles**, **full screen**, **volume** and **speed**.

| Shortcut | What it does |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Back / forward 5 seconds |
| `Ctrl+←` / `Ctrl+→` | Previous / next checkpoint |
| `↑` / `↓` | Volume |
| `M` | Mute |
| `C` | Subtitles |
| `F` | Full screen (`Esc` to exit) |
| `<` / `>` | Speed |

### 4. Transcribe what was said

In the player, **"📝 Transcribe"** turns the video's audio into text with
timestamps. It works with English, Spanish and many other languages (it
detects the language on its own):

- **High accuracy** (recommended): quality similar to Teams recordings, even
  with background noise. Takes longer.
- **Fast**: good with clear audio.

The app tells you how long it will take before starting. Afterwards you can
**read the transcript** synced with the video (click a phrase to jump there),
**search** for words, show **subtitles** and **export** it.

The first time, it downloads the transcription engine (~560 MB with High
accuracy; an internet connection is only needed that one time).

### 5. Share and export

- **Transcript** to Word or text (with your checkpoints as section headings)
  or as subtitles (.srt for VLC/PowerPoint, .vtt for YouTube).
- **Checkpoints** to Word or Markdown, with thumbnails.
- **Cut a clip** between two moments, as .mp4, ready for WhatsApp, email or
  Teams.
- **Share with checkpoints**: a copy of the video with the checkpoints inside;
  anyone who opens it with this app sees them automatically.

## Privacy

- **Everything stays on your computer.** Recordings are saved wherever you
  choose and transcription runs on your computer: audio and video are never
  uploaded to any server.
- The app only connects to the internet to download the transcription engine
  the first time you use it.

## If something goes wrong

- **The app closed while recording**: when you open it again it offers to
  **"Recover"** the recording (at most the last second is lost).
- **The disk is filling up**: the app warns you and, if needed, stops and
  saves the recording on its own.
- **My voice is not in the recording**: check that "Record my microphone" is
  on and that the meter moves when you speak. If no microphone is connected,
  the app records anyway and tells you.

## Uninstall

From **Windows Settings → Apps**, or with the uninstaller in the Start menu.
Uninstalling **does not delete your recordings** or your library; if you also
want to delete the app's settings, delete the folder
`%APPDATA%\grabador-checkpoints`.
