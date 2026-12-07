# Snappy Snap — every shortcut

Version 0.32.0. Everything in the first table is editable in **Settings…**
(tray icon → Settings). The rest are fixed.

On a Mac build, `Ctrl` means `Cmd`.

---

## Global hotkeys

These work from anywhere, whatever app you are in.

| Shortcut | What it does |
|---|---|
| `Ctrl+Shift+1` | **Region** — freeze the screen and drag a rectangle |
| `Ctrl+Shift+2` | **Active window** — grab the focused window, no dragging |
| `Ctrl+Shift+3` | **Mark up** — drag a region, then draw on it before it is copied |
| `Ctrl+Shift+4` | **Terminal text** — the focused terminal's whole scrollback, as text, keys masked |
| `Ctrl+Shift+5` | **Batch** — collect several grabs, then hand them over together |
| `Ctrl+Shift+6` | **Whole screen** — the screen your cursor is on, no rectangle |
| `Ctrl+Shift+7` | **Record a clip** — drag a rectangle and it records video; press again to stop |
| `Ctrl+Shift+O` | **Copy text** — OCR a region straight to the clipboard |
| `Ctrl+Shift+P` | **Pin** — float a region on top as a reference |
| `Ctrl+Shift+S` | **Session shelf** — show or hide the strip of recent snaps |
| `Ctrl+Shift+Space` | **Capture bar** — show or hide the floating bar |
| *not set* | **All monitors** — every screen stitched into one image |
| *not set* | **Idea board** — a region pinned straight to your AI Launchpad board |
| *not set* | **Google Photos** — a region uploaded straight to your Photos library |

The last three have no default because they are not wanted by everyone. Give
them a shortcut in Settings if you want them.

For a wallpaper or a cheat sheet, [SHORTCUTS-LIST.txt](SHORTCUTS-LIST.txt) has
the same hotkeys as plain name-and-keys pairs, ready to paste.

---

## While you are dragging a region

| Shortcut | What it does |
|---|---|
| *drag* | Draw the rectangle |
| `Space` *(hold)* | Slide the whole rectangle without resizing it |
| `Z` | Hide or show the pixel magnifier for this grab |
| `Esc` | Cancel |

### If "Adjust the region before capturing" is on

The rectangle stays live when you let go, instead of capturing immediately.

| Shortcut | What it does |
|---|---|
| `Enter` | Capture what is shown |
| *double-click inside* | Capture what is shown |
| *drag inside the box* | Move it |
| *drag a handle* | Resize from that edge or corner |
| `Ctrl` + *drag a corner* | Resize, keeping the proportions |
| `←` `→` `↑` `↓` | Move by one pixel |
| `Alt` + arrows | Move by ten pixels |
| `Shift` + arrows | Resize by one pixel |
| `Ctrl+Shift` + arrows | Resize about the centre, two pixels |
| *click outside the box* | Start a fresh rectangle |
| `Esc` | Cancel |

---

## The capture bar

| Shortcut | What it does |
|---|---|
| `1` … `9`, then `0` | Pick a mode, left to right; `0` is the tenth |
| `R` | Pick Record |
| `Enter` | Capture in the current mode |
| *double-click a mode* | Pick it and capture at once |
| `Esc` | Close the bar, or close the Options menu if it is open |

The modes in order: region, window, whole screen, mark up, terminal, copy text,
pin, batch, record, then idea board and Google Photos.

The last two only appear once you have set them up, so the numbers for
everything else never move.

---

## While recording a clip

A small bar sits under the area being recorded (it is not in the video), and a
red dashed outline marks the area.

| Shortcut | What it does |
|---|---|
| `Ctrl+Shift+7` again | Stop and save |
| **Stop** | Stop and save |
| **✕** or `Esc` on the bar | Cancel — nothing is saved |
| **/ 0:20 ▾** on the bar | Change the time limit for this clip — 10 s up to 5 min, or no limit |
| *drag the bar* | Move it out of the way |

Clips stop on their own at the limit in Settings (20 seconds unless you change
it; "No limit" still stops at 10 minutes). Picking a limit from the bar also
makes it the new default. They save as MP4 next to your snaps, land on the
shelf with a ▶ badge, and the file is copied, so `Ctrl+V` in Slack, Teams or a
chat attaches it, or drag it off the shelf straight into a chat. Clips are
saved as standard MP4s, so WhatsApp and other strict apps take them.

### A clip on the shelf — right-click

| Item | What it does |
|---|---|
| **Play** | Open it in your video player |
| **Pin on top (loops)** | Float it over everything, playing on a silent loop — `Space` pauses, scroll to resize, `Esc` closes |
| **Trim…** | Cut the start and end (below) |
| **Snap a frame…** | Pick a moment and save it as a picture — then every picture action (share link, pin, copy text, Google Photos) works on it |
| **Copy file** | Paste it into a chat as an attachment |
| **Copy as GIF** | Makes a GIF beside the clip and copies it — GIFs play inline in Slack, Teams, GitHub and email. It goes on the shelf with a GIF badge |
| **Upload to Google Photos** | Sends the clip to your album |
| **Open with…** / **Show in folder** / **Remove from shelf** | As for pictures |

A GIF on the shelf has **Copy file**, **Pin on top** (it animates), **Upload to
Google Photos**, **Open with…**, **Show in folder** and **Remove from shelf**.

## Trimming a clip

After each clip the trimmer opens so you can cut the start and end. Drag the
two handles on the timeline (or click anywhere on it to move the playhead).
Turn it off with **Open after every recording** in the trimmer or **Open the
trimmer after each clip** in Settings. You can always trim later from the
shelf's right-click menu.

| Shortcut | What it does |
|---|---|
| `Space` | Play / pause — loops the selection |
| `I` / `O` | Start / end at the playhead |
| `←` / `→` | One frame back / forward (`Shift`: one second) |
| `Home` / `End` | Jump to the start / end handle |
| `S` | **Snap frame** — the frame under the playhead becomes a snap (saved, on the shelf, copied) |
| `Enter` | **Save trimmed** — replaces the clip (the original goes to the Recycle Bin) |
| `Esc` | **Keep full** — leave the clip as it was |
| **Delete clip** | Throw it away (Recycle Bin) |

---

## The mark-up editor

### Tools

| Key | Tool |
|---|---|
| `P` | Pencil, freehand |
| `L` | Line — `Shift` snaps to 45° |
| `A` | Arrow — `Shift` snaps to 45° |
| `B` | Box — `Shift` for a square |
| `F` | Filled box |
| `O` | Ellipse — `Shift` for a circle |
| `H` | Highlighter |
| `T` | Text |
| `N` | Numbered step — click to drop 1, 2, 3… |
| `M` | Pixelate |
| `X` | Blur / redact |
| `V` | Move and select |
| `I` | Eyedropper — click a pixel to take its colour |

### Everything else

| Shortcut | What it does |
|---|---|
| *mouse wheel* | Step the line thickness up or down |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Delete` or `Backspace` | Remove the selected shape |
| `←` `→` `↑` `↓` | Nudge the selected shape by one pixel |
| `Shift` + arrows | Nudge by ten pixels |
| `Enter` | Copy and done |
| `Esc` | Cancel, or cancel the eyedropper if it is armed |

A shape is selected the moment you place it, so you can nudge it straight away
without switching to the move tool. Numbered steps renumber themselves when you
delete one.

Finish buttons: **Photos** uploads it to Google Photos, **Board** pins it to
your idea board, **Pin** floats it on top,
**Link** uploads it and copies a seven-day URL, **Beautify** opens it in Snappy
Frame, **Copy & Done** copies and saves.

---

## A pinned image

| Shortcut | What it does |
|---|---|
| *mouse wheel* | Resize it |
| `+` or `=` | Bigger |
| `-` | Smaller |
| `0` | Back to full size |
| `F` | Dim it so you can read through it |
| `Ctrl+C` | Copy it |
| `Esc` | Close it |
| *drag anywhere* | Move it |

---

## The session shelf

Mouse only.

| Action | What it does |
|---|---|
| **+** button | Take a snap straight onto the shelf; right-click it for every other mode |
| *drag a thumbnail out* | Drop the real file into any app that takes one |
| *drag the header* | Move the shelf, including onto another monitor |
| *double-click a thumbnail* | Show that file in Explorer |
| *right-click a thumbnail* | Share link, copy, pin on top, send to idea board, upload to Google Photos, **copy text** (Windows OCR) or **copy text with Claude**, combine with others, open with, show in folder, remove |
| *middle-click a thumbnail* | Remove it from the shelf |
| **S** button | Cycle the thumbnail size: small, medium, large |
| 🔓 button | Lock the shelf so it cannot be dragged |
| 🗑 button | Clear the shelf |
| ▸ button | Hide it |

---

## The combine window

Tray → **Combine images…**, or right-click the shelf's **+** button, or
right-click any shelf thumbnail. Mouse only.

| Action | What it does |
|---|---|
| *click a tile* | Tick it; the badge shows its place in the order |
| *click it again* | Untick it, and the rest renumber |
| **Layout** | Column, row or grid |
| **Columns** | Grid only; empty means it picks for you |
| **Sizes** | Native never rescales; Match lines them all up |
| **Gap** / **Border** | Space between the images, and around them |
| **Background** | White, dark, or none for transparency |
| **Add files…** | Bring in an image the shelf does not have |
| **Copy** | The combined image to the clipboard |
| **Save & add to shelf** | A new PNG in your save folder; the sources are untouched |

---

## Command line

Launching the app again does not start a second copy. It hands the command to
the one in your tray, which performs the capture.

```
"Snappy Snap.exe" --region                      # the marquee (also the default)
"Snappy Snap.exe" --window                      # the active window
"Snappy Snap.exe" --screen                      # the screen under the cursor
"Snappy Snap.exe" --all                         # every monitor, stitched
"Snappy Snap.exe" --markup                      # region, then the editor
"Snappy Snap.exe" --ocr                         # region, as text
"Snappy Snap.exe" --pin                         # region, floated on top
"Snappy Snap.exe" --batch                       # region, added to the batch
"Snappy Snap.exe" --board                       # region, pinned to the idea board
"Snappy Snap.exe" --photos                      # region, uploaded to Google Photos
"Snappy Snap.exe" --bar                         # show or hide the capture bar
"Snappy Snap.exe" --shelf                       # show or hide the shelf
"Snappy Snap.exe" --record                      # drag a region, record it as a clip
"Snappy Snap.exe" --record-screen               # record the whole screen under the cursor
"Snappy Snap.exe" --stop                        # stop the clip being recorded
```

Add any of these to a capture:

```
--delay 3000              wait three seconds first (up to 60000)
--path "D:\Shots"         save this one somewhere else (implies saving)
--clipboard               copy it, whatever the setting says
--no-clipboard            do not copy it
--save / --no-save        force saving on or off for this capture
```

Options with no mode still mean *capture a region*. Unknown flags are ignored,
and launching with no flags at all just starts the app.

---

## Filename tokens

For the **File name** box in Settings. Anything else you type is kept as it is.

| Token | Example |
|---|---|
| `{date}` | 2026-09-15 |
| `{time}` | 16.05.09 |
| `{datetime}` | 2026-09-15 16.05.09 |
| `{year}` `{month}` `{day}` | 2026 · 09 · 15 |
| `{hour}` `{minute}` `{second}` | 16 · 05 · 09 |
| `{app}` | Chrome — window grabs only |
| `{width}` `{height}` | 1920 · 1080 |

Leave the box empty for the built-in naming.
