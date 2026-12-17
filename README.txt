EVERY GOOD GIFT v2.4 — A Little More Love
Independent Bible-inspired personal journal; not an official Jehovah’s Witnesses app.

INSTALL UPDATE
1. Export a usable backup from the existing app, preferably password-protected.
2. Extract the ZIP and upload all 37 files to the root of the same GitHub repository:
   https://github.com/every-good-gift/every-good-gift.github.io
   Commit together to main. Existing app-v23.js and v23.css may remain on the repository; the new index references only the version 2.4 files.
3. Confirm successful Pages deployment in Actions. Open the same website online:
   https://every-good-gift.github.io/
4. In Settings > Help & Support > App updates, check for an update. Finish and save any open writing before reopening. Version 2.4 is displayed in Settings.
5. Do not uninstall or clear site data. Test on actual devices before wider distribution.

WHAT IS NEW
- All nine approved companions have local frame-based animations with localized artwork movement on Hug and Another Hug. Daytime open-eye/blink frames, breathing and evening sleepy appearance; respect motion Off and system Reduce Motion. The original art is retained as the resting pose. Shared messages, saved hugs, names and optional companion setting are unchanged.
- Remember > A year of good gifts: choose a year, Preview booklet, Download PDF or Share PDF. The PDF is produced entirely on-device without the print dialog. Each page is rendered as an image in the PDF (text is not selectable/searchable). Includes cover, gifts, photos, reflections, scriptures, people and qualities; separate prayer journal and saved hugs are not included. Share requires browser file sharing support; if unavailable, download and share from Files. Some mobile browsers may open the PDF instead of downloading automatically. Optional Print remains dependent on browser support.
- Decorative header motifs are placed in their own area before the scripture, rather than behind text or cards. Added bottom scroll space for the floating companion.
- Photo capture/attachment workflow, existing storage keys, PIN vault format, and journal features retained from revised v2.3. Backup metadata now says 2.4. No account, cloud storage, analytics or external PDF library added.

PRIVACY
Exported PDFs and regular JSON backups are separate unencrypted files. Keep them secure. PIN is optional and cannot protect files outside the app. A compromised device, browser or malicious authorized update can expose journal data. Existing AES-GCM vault and CSP code retained, not independently audited. Use device security and secure backups. Hosting may process ordinary connection data. External scripture links use their destination website.

VERIFICATION / LIMITATIONS
JavaScript syntax and unique HTML IDs verified; all files referenced in offline cache exist. Simulated Chromium using embedded assets, in-memory storage and CSP removed only in the test harness: existing sample v2.3 gifts, prayers and preferences loaded; all nine pet selections, Hug and Another Hug, disable/re-enable, and multi-page PDF download tested. PDF file parsed and sample pages rendered successfully. Browser navigation was blocked in the environment, so live service worker installation, actual offline behavior, update migration, iOS/Android share sheets, real storage and PIN flows remain to be verified. No live website or repository has been modified. This is a release candidate. Test with sample entries and back up before deployment.
