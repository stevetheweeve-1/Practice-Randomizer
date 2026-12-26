# Random PDF

A local web app that displays score PDFs from a folder you choose on your computer. Each score appears once per round before the app reshuffles the collection.

## Run it

1. From this folder, run:

   ```sh
   python3 app.py
   ```

2. Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser.

Use **Next now** to advance without waiting; it still will not repeat a PDF within the current round.

Set the number of seconds in **Display each PDF for** and press **Apply** to change the rotation time. Values from 1 to 3,600 seconds are supported.

Click **Choose folder** or drag one score folder from Finder onto the button or the text beside it. The app includes PDFs in subfolders and reads settings and saved sections from the top level of the folder. Its score PDFs become the active rotation for the current browser session; no files are uploaded or copied.

Keep the full-score PDF, `practice-settings.json`, and (when you create sections) `score-sections.json` in one parent folder. **Full score** displays the PDFs in that folder. **Saved sections (random)** rotates the sections defined in `score-sections.json`. **One section** lets you select one saved section and keeps it displayed while dynamics refresh each interval; tempo also refreshes unless Build up is progressing across the session.

**Saved sections** is the default practice mode.

Choose **Saved sections** to practice from the start of the PDF to the end, or **Saved sections (reversed)** to practice from the end back to the start. Sections are ordered by their earliest fragment's page and position, regardless of when they were saved. Crops whose top edges differ by no more than a quarter of the shorter crop's height are treated as the same line and ordered left to right. Each section keeps its fragments in their saved reading order. With multiple source PDFs, source paths are sorted by name (using numeric order for numbers), then sections by position; reversed mode reverses that entire sequence. Both modes display every section once before the round completes.

Use **Total session time** to set the length of the whole round in minutes. The app divides that time across every PDF, distributing any extra seconds so the total is exact, and displays a session countdown timer. In **One section** mode, it instead sets the total practice duration while tempo and dynamics refresh at the selected interval. Both timing fields apply when you finish editing and leave the field. Outside **One section** mode, editing **Display each PDF for** clears total session time and returns to manual timing. Clearing **Total session time** removes the optional total timer. With the Build up tempo method, every calculated PDF duration must be at least 60 seconds.

Press **Volume** beside the slider to mute the metronome while keeping the visual beat indicator running. The button changes to **Muted**; press it again to restore sound at the selected volume. Starting a session enables audio unless muted. Browsers require an interaction before allowing audio playback.

Use the **Volume** slider beside the mute button to adjust metronome loudness from 0% (silent) to 100% (full volume), starting at 75%. The slider uses a logarithmic audio scale: nonzero positions span approximately −40 dB to 0 dB, with 50% at −20 dB and 75% at −10 dB. At full volume, peak amplitude is 0.80 for regular beats and 1.00 for accented beats. Changes apply immediately. The setting lasts for the current page session, including when sound is turned off and back on.

Use **Stop session** to pause PDF rotation while the metronome continues at its current tempo. Press **Resume session** to continue the displayed PDF with its remaining time and Build up progression.

Choose the folder and practice settings on the setup screen first. Starting the session switches to a focused PDF practice screen; use **End session** to return to setup.

Set **Time signature** in `x/y` format (for example, `3/4` or `6/8`). Every beat uses the same normal click by default. Check **Accent first beat** beside the mute button to play the first beat of each measure with a louder, higher click. Changes apply on the next beat without resetting the tempo or measure position. This choice stays in effect until you reload the page, including when you mute the sound or start another session.

Use **BPM range** to set inclusive lower and upper limits (1–300) for the Random BPM and Build up methods.

stephen adding stuff

## Practice history

Use **Practice history** on the setup screen to review active practice time for today, the last 7 days, and the last 30 days. The app also records the score or saved section, practice mode, tempo changes, and dynamics instruction for each completed session. Time spent paused is excluded.

History is stored locally in your browser; score files and full local folder paths are never uploaded. Use **Download practice history** to create a JSON backup or move the history to another browser with **Import practice history**. Clearing browser data can remove local history, so download a backup if you want to keep it.

## Folder-specific practice settings

Set **BPM range**, **Target tempo**, and **Time signature** in the setup screen, then click **Download practice-settings.json** to export them. Place the downloaded file in your score folder, replacing the existing file if present. The download includes only these settings; tempo method and other session choices are not exported. Invalid values must be corrected before downloading.

To give one score folder its own tempo range and time signature, add a file named
`practice-settings.json` at the top level of that folder:

```json
{
  "minBpm": 72,
  "maxBpm": 108,
  "timeSignature": "7/8",
  "targetTempo": 120
}
```

All three values are required. `minBpm` and `maxBpm` must be whole numbers from
1 to 300, with the minimum no greater than the maximum. The time signature must
use a numerator from 1 to 32 and a denominator of 1, 2, 4, 8, or 16. `targetTempo` is optional and must be a whole number from 1 to 300. If it is omitted, the app uses the value in its Target tempo field (60 BPM by default). When the round completes, the app shows the full score and the metronome continues at the target BPM until **End session** is selected.

## Section Editor

Use **Open Section Editor** after choosing a folder to turn a full-score PDF into practice sections. Select the source PDF, enter a section name, click **Add fragment**, and drag around each line in reading order. Previously saved fragments for the active score and page appear as color-coded dashed overlays, with a legend below the page controls, while the section you are creating remains orange. Use the page buttons when a section spans pages. The practice display stacks the saved fragments vertically. The list below the page shows their reading order; use **Remove** to delete an unwanted fragment before saving.

Click **Save section** to keep the section in the current browser session, then **Download score-sections.json**. Put that downloaded file at the top level of the same folder as the source PDF. When you select the folder again, the app imports it automatically; choose **Saved sections (random)** as the practice mode to rotate those sections.

Existing `practice-sections.json` files still import automatically. You can rename them to `score-sections.json` without changing their contents. If both files exist at the top level, the app uses only `score-sections.json`. New downloads always use the new filename.

The file format is:

```json
{
  "version": 1,
  "sections": [
    {
      "name": "Measures 9–20",
      "source": "Full Piece/prelude.pdf",
      "fragments": [
        { "page": 1, "x": 0.1, "y": 0.18, "width": 0.8, "height": 0.12 }
      ]
    }
  ]
}
```

The `source` path is relative to the folder you choose. Coordinates are stored as fractions of a page, which makes the file portable across screen sizes. Browser security prevents the app from writing directly back into the chosen folder, which is why it downloads the JSON file.

Use **Tempo method** to choose **Random BPM**, **Build up**, **Half target**, or **Target**. All dropdown selections apply automatically without an Apply button. BPM range and Target tempo also apply automatically when you finish editing and leave the field; invalid values show a message and keep the last valid setting. **Target** keeps the metronome at the target tempo. For per-section timing, Build up requires a display time of at least 60 seconds. It resets to the low BPM whenever a new PDF appears, then calculates equal 30-second increases that reach the high BPM before the next PDF. For Random BPM and Build up, select **Use minimum, target, and maximum tempos only** to limit Random BPM to those three values and divide Build up into equal low-, target-, and high-tempo stages. In that mode, the target must fall within the BPM range. Tempo method is chosen in the app and is not read from `practice-settings.json`; it defaults to Target. If the file is absent or invalid, the app uses its normal starting values.

Turn **Dynamics practice** on to display one randomly selected instruction for each PDF: piano, mezzo-piano, mezzo-forte, forte, crescendo, or decrescendo. The instruction remains until the next PDF appears. Dynamics practice defaults to off and is configured only in the app.

To adjust existing sections during setup, choose a source PDF and select a section in **Edit section**, or turn off drawing and click a saved rectangle. Drag a fragment to move it, or drag its edge/corner handles to resize it. Choose **Add fragment** to draw more crops; turn it off to resume moving and resizing. You can also rename the section and remove its fragments. **Save changes** replaces the selected section; **Cancel changes** restores its saved version. **Delete section** removes the selected section after confirmation, including any unsaved edits to it. Choosing **New section** creates a separate section. Page navigation preserves edits, and switching sections or PDFs asks before discarding changes. Download **score-sections.json** after saving or deleting to keep the changes for your next session. You can download an empty section list after deleting the final section; replace the JSON file in your selected folder to persist the deletion.

Use the **Metronome clicks** radio buttons beside **Accent first beat** at the top of the page to choose **Every beat** (one click per time-signature beat), **One click per bar**, or **Two clicks per bar** (available when the time-signature numerator is divisible by 4). Changes take effect immediately during playback. Two clicks are evenly spaced at the start and midpoint of the bar. Changing to an incompatible time signature resets Two clicks to Every beat. Tempo is measured in quarter-note BPM: at 120 BPM in 4/4 these options click every 0.5, 2, and 1 seconds respectively. In 6/8, Every beat clicks every 0.25 seconds and One click per bar every 1.5 seconds. The first click of each bar follows the accent setting. Changing the click pattern starts a new bar; the choice persists for the current page session.

In **One section**, **Full score**, and **Saved sections (selected)** with exactly one section checked, **Build up** spans the entire **Total session time** (required, at least one minute). The refresh interval only refreshes dynamics; automatic refreshes and **Refresh now** do not restart the tempo ramp. The **Increase metronome speed every** field controls the step interval and defaults to 30 seconds for session-wide Build up. Other practice modes keep 30-second steps. Build up uses three equal session-wide stages with **minimum, target, and maximum tempos only**. Pausing freezes the ramp and resuming continues it. Other practice modes retain their per-section Build up.

Use **Saved Sections (selected)** to practice a subset. Choose **Random**, **Score** (the default), or **Reverse** from **Order** to control playback order. Check sections grouped by source PDF, or use **Select all** and **Clear all**. At least one section is required to start. Imported sections begin selected; choices survive mode changes and sessions until you reload or choose a new folder. Editing preserves selection, deleted sections are removed, and new sections start unchecked. Total session time is divided among the selected sections. Selections are not stored in score-sections.json.

Use **Tempo** beside the metronome display during practice to enter 1–300 BPM. Press Enter or leave the field to apply. Manual tempo pauses automatic tempo changes for the current section without changing session timers or saved tempo settings. The next section resumes the configured method; in **One section** mode, manual tempo persists across refreshes. **Resume** restores automatic tempo (Build up resumes at the current elapsed position). Live tempo also works while rotation is paused and after a round completes, until **End session**.
