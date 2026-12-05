# HOME EMOM
Free beginner home workout app. ONE MINUTE. ONE MOVE.
Plain HTML/CSS/JS. No backend, no accounts, no dependencies.

## Files
- index.html – page structure
- style.css – design (colours are at the top: --accent, --bg, --card)
- app.js – workouts (top of file), timer and history
- manifest.json, service-worker.js – installable + offline
- icons/ – app icons; guide/home-emom-guide.pdf – the PDF guide
- _headers – Netlify settings (keeps updates fresh)

## Deploy on Netlify (free)
1. Unzip home-emom.zip. You should see index.html directly inside the folder.
2. Go to https://app.netlify.com/drop and sign up/log in (free).
3. Drag the unzipped home-emom FOLDER onto the drop area.
4. Netlify gives you a URL like https://random-name.netlify.app. Open it.
5. Optional: Site configuration > Change site name to get https://home-emom.netlify.app. Share that link.

## Test on Android
1. Open the URL in Chrome. Let it load fully once (this caches the app).
2. Start a 12-minute workout, pause, resume, switch tabs, lock the phone, come back. The timer stays correct.
3. Turn on airplane mode, close the tab, reopen the link: the app should still load.
4. Tap DOWNLOAD WORKOUT GUIDE to check the PDF.

## Install on Android
Chrome menu (three dots) > Install app (or Add to Home screen). Launch from the home screen icon.

## iPhone limits
- Install via Safari only: Share > Add to Home Screen.
- Offline works after first load, but iOS can clear stored data if the app is unused for weeks.
- Vibration is not supported on iPhone; the beep still works if the phone is not on silent.
- Screen lock can pause web audio; the timer stays accurate and catches up when you unlock. Keep the screen on during workouts (the screen-keep-awake feature works on newer iOS).

## Updating the app
Edit files, then change VERSION in service-worker.js (e.g. home-emom-v2) and re-upload, so phones get the new version.
Change reps: edit the PROGRAMMES list at the top of app.js.

## v2 additions
Voice announcements (rounds, minutes, exercises, halfway, 10 seconds left, 3-2-1 beeps), weekly workout days, progress chart, and calendar reminders (.ics). Service worker VERSION is now home-emom-v2.

## v3 additions
3-minute guided warm-up, EASIER/STANDARD/HARDER rep levels (about 30% fewer/more; standard = original guide reps), and a share button. Service worker VERSION is now home-emom-v3.

## v4 additions
Animated exercise demos (assets/exercises/*.svg, one per exercise, named after the exercise). They show on the timer screen, as thumbnails in the move list, and full size when you tap a move. Service worker VERSION is now home-emom-v4. If you add a new exercise, add a matching SVG and list it in service-worker.js.

## v5 additions
Third programme: MAMA (P1-P4), gentle post-birth workouts for vaginal and C-section recovery, with a doctor-clearance check before the first workout, 12/16 minute options only, and a gentler warm-up. Edit the `mama` list at the top of app.js to change it. Service worker VERSION is now home-emom-v5.


## v17 additions
KEGEL section (pelvic floor) for men and women: routines KM1/KM2 (men), KW1/KW2 (women; KW2 hidden in MAMA), guided timer (45 s work, 15 s rest, SQUEEZE 3 s / RELAX 4 s cues, voice and beeps), moving stick-figure demos (ex-*.svg). Edit the `KM` and `KEGEL` lists at the top of app.js. Service worker VERSION is now home-emom-v17.
