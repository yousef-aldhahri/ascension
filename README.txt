ASCENSION (PWA) with progression system - what is in this ZIP
index.html     the app (all logic and UI)
sw.js          offline support (cache is now "ascension-v2")
manifest.json  lets Android install it (unchanged)
icon-192.png, icon-512.png   app icons (unchanged)
README.txt, CHANGELOG.txt, TEST-REPORT.txt   documentation (safe to leave out of the upload)

!!! READ BEFORE DEPLOYING !!!
1. Browser storage belongs to the ORIGIN (e.g. https://yourname.github.io), not to the folder or repository.
   If you put this version in a second repository under the same github.io address, it opens the SAME
   database as your live app and upgrades it to version 2. Your live (old) app would then stop opening its data.
   To test safely use a different origin (another GitHub account, Netlify/Cloudflare preview, or
   http://localhost on your computer), or accept the upgrade and deploy it as your real app.
2. Before the first launch of this version: open your CURRENT app > Settings > Export backup and keep the file.

DEPLOY (Android / GitHub Pages)
- Upload index.html, sw.js, manifest.json, icon-192.png, icon-512.png together to the repository root (replace the old ones).
- Wait about a minute, open the address in Chrome on the phone. The old version may show once; close and reopen the app
  (or reload) and the new "Progress" tab appears. Installed apps update the same way.
- Install: Chrome menu (three dots) > Install app / Add to Home screen (needs https, which GitHub Pages provides).

DATABASE MIGRATION (version 1 -> 2)
- Database name "ascension" is unchanged. Version goes 1 -> 2.
- On upgrade the app only creates stores that do not exist yet: xpLedger, chests, rewards, quests.
  The six original stores (activityTypes, activities, muscles, exercises, sessions, settings) are never touched,
  deleted, cleared or recreated. A fresh install creates all ten.
- Progression settings (weekly targets, cardio flags, equipped items) are one extra record, id "gami", inside the
  existing settings store. Your original "main" settings record is not modified.
- First launch: XP is calculated once from your existing sessions and activities (backfill). Opening the app
  again never pays them twice: every XP row is keyed to its source record.

BACKUPS
- New backups use format version 2 (all ten stores). Old version 1 backups still import.
- Importing validates the whole file first, then replaces data in ONE all-or-nothing transaction.
- Importing an old v1 backup replaces training/activity data but KEEPS your current chests, rewards, personal quests and
  quest history; XP is recalculated from the restored records. The app tells you this before and after.
- Settings > "Export v1-format backup" writes a file the previous app version can import (no progression data).

ROLLBACK
The old code opens the database as version 1, and a browser refuses to open a version-2 database that way, so just
re-uploading the old files is NOT enough once this version has run. To go back safely:
  1. In this version: Settings > Export v1-format backup (and also a normal Export backup). Keep both files.
  2. Upload the old files again.
  3. In Chrome: site settings for your address > Clear data (this removes the version-2 database), reload.
  4. In the old app: Settings > Import and choose the v1-format file.
Do not clear site data before you have the backup file safely stored somewhere outside the browser.

Your data stays on your phone. Use Settings > Export backup regularly.
