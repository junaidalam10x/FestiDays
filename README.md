# FestiDays

Android app: upcoming Indian festivals and holidays, your own events, and two home-screen widgets.

- Year dots widget: one dot per day (white = past, red = today, amber = festival, grey = future) with "Nd left · P%".
- Next festival widget: days left to the next event and the two after it.
- Add your own events in the app (long-press one to delete it).

## Build the APK with GitHub Actions

1. Push all of these files to a GitHub repo on the `main` branch.
2. Open the repo's **Actions** tab and wait for "Build APK" to finish (about 3-5 minutes).
3. Open the repo's **Releases** page, download `FestiDays.apk` on your phone, and install it.
   (Android will ask you to allow installs from your browser or Files app.)
4. Long-press the home screen, choose Widgets, and add **Year dots** and **Next festival**.

If the Action fails, open the failed run and copy the red error text.

## Edit festival dates

Edit `app/src/main/assets/events.json`. Fixed-date days use `"repeat": "yearly"`.
Moon-dependent dates (Eid, Muharram, Holi) can shift by a day. Fix them there, commit, and the next build uses them.
