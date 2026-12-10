# T-960 flight checklist: Android version

This is the same checklist as the PC app (`..\t960_checklist`), built as a web app that installs on an Android phone from Chrome. It uses the same `checklist.json`, the same rules, the same voice commands and the same record format.

## Same as the PC app

- Setup gates S1–S15 block a live preflight until they are all done. Rehearsal ignores the gates and labels the record "REHEARSAL - not a flight record".
- Only an explicit **Check** advances. **Hold** beats everything. **Clear hold** goes back to the same line, which must be checked again.
- Critical items cannot be N/A. N/A is touch-only and needs a reason. E5 (pilot go) can only be confirmed by touch.
- A voice "check" counts only after the line has been read in full and 0.6 s have passed. While a line is being read, only HOLD is listened for, and audio heard during reading is thrown away.
- Beeps: one high tone for check, two falling tones for hold.
- The record is rewritten after every action. If the app is closed mid-list, **Resume** is offered for 20 minutes. After that the list is recorded as abandoned.

## Different on the phone

- **Voice recognition** uses Chrome's speech recognizer, not the Vosk model. On most phones it is Google's online service and needs signal. If the home screen shows **Download offline voice**, tap it once while you have signal, and voice then works with no signal. Buttons always work offline.
- Chrome on some phones plays a short chime each time listening restarts, which is after every line. That is Android, not the app.
- **Records** are kept on the phone. Under **Completed checklists**, tap **Share** to send one to OneDrive, so it sits with the PC records.
- **Setup gates** are kept on the phone. To copy them from the PC, put `t960_checklist\state\setup.json` on the phone (for example through OneDrive), then use **Import gates from PC**.
- The screen stays on while a checklist is running or voice is on.

## Putting it on the phone

The app must be served over HTTPS to install and to use the microphone. Upload this whole folder to any static host (GitHub Pages, Netlify, Cloudflare Pages). Then on the phone:

1. Open the address in **Chrome**.
2. Tap the ⋮ menu → **Add to Home screen** → **Install**.
3. Open it from the home-screen icon once while you have signal, so everything is cached for offline use.
4. Tap **Voice on** and allow the microphone.

## Changing the checklist

Edit `checklist.json` (copy it from `..\t960_checklist` if you changed the PC one). In `sw.js`, change `VERSION` (for example to `t960-v2`) so phones pick up the new copy, then upload again.

## Not tested

The rules and the voice-command handling were tested in a desktop browser at phone size. Real speech recognition and reading aloud on your phone and headset were not tested. Do a rehearsal first.
