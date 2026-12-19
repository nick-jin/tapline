# Tapline

Tapline is a beatmap recorder for osu!. You load a song and play it slowly, then tap and drag where and when you want notes. Tapline records where you tapped and turns it into an osu! level.

## In-Progress

Currently working on snap to shape feature for drag clicks. 

## Instructions

Open `index.html` in a browser. Nothing needs to be installed or built. It works on Windows and macOS.

- **Windows:** Chrome or Edge.
- **macOS:** Chrome, Edge or Safari. Shortcuts use **⌘** where Windows uses **Ctrl** (⌘Z undo, ⇧⌘Z redo, ⌘S save, ⌘A select all), and the **Delete** key removes notes. Pinch the trackpad over the timeline to zoom. Safari only plays OGG files on recent versions, so use MP3 or WAV if a song won't load.

1. Click **Load song** (MP3, OGG or WAV), or try the demo beat.
2. **Record mode**: press **Space** to play the song slowly.
   - A tap makes a circle.
   - A drag makes a slider.
   - Spinning twice or more makes a spinner.
   - You can also hover a pen and hold **Z** or **X**.
   - Turn on **Quantize** before recording to move taps and slider releases to the nearest 1/8 or 1/3 of a beat. Set the BPM and offset first. In Edit mode, you can select notes and click **Quantize** to fix only those.
3. **Edit mode**: move notes on the field, retime them on the timeline, delete them, and undo or redo.
4. **Test mode**: watch the level played back with your recorded cursor moves, or play it yourself to get a score.
5. **Save / export** downloads an `.osz` file. On Windows, double-click it to import it into osu!. On macOS, open it with osu!lazer, or drag it onto the osu!lazer window.
