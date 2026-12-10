VERSION 2.1 — MAKE IT YOUR OWN EDITION
12 selectable themes, font, text size and decoration settings. Existing journal and profile storage keys are unchanged. Back up your journal before deploying. Upload to the same repository and keep the same URL.

EVERY GOOD GIFT — VERSION 2.0
A little journal of Jehovah's loving care. Inspired by James 1:17.
Independent personal journal; not an official Jehovah's Witnesses app.

UPDATE YOUR EXISTING GITHUB PAGES APP
1. In your existing installed app, go to Settings > Download backup. Save the JSON file somewhere private. Do this on each device with entries; v1.2 does not include your name in backups, so note it separately.
2. Extract this ZIP. For a local test, open index.html in Chrome or Edge, enter a test name and record a test gift. You can also restore a COPY of a v1.2 backup to test compatibility. This local test is separate from your published journal.
3. In your EXISTING GitHub repository, use Add file > Upload files. Upload the seven extracted files at the repository root (replace matching files), then Commit changes. Do not upload backups or the ZIP itself. Keep the existing Pages URL, manifest ID, start URL and scope.
4. Confirm the GitHub Pages deployment completes. Open the installed app while online, close it fully and reopen if necessary. In v2.0, Settings > Check for updates can check for subsequent versions. If an update banner appears, finish saving any open writing before reloading.
5. Confirm your existing name, gifts, prayers, favorites and scriptures still appear. If anything is missing, do not clear app data or uninstall. Restore from your private backup if necessary. Use the original version from Git history if rollback is needed; v1.2 may discard new photo fields if used to edit entries after rollback.

INSTALLATION
- iPhone/iPad: Safari > Share > Add to Home Screen > Add (enable Open as Web App if shown).
- Android: Chrome > menu > Install app or Add to Home screen.
- Windows: Chrome or Edge > install icon or browser menu > Install app.
- macOS: Safari (macOS Sonoma or newer) > File > Add to Dock, or Chrome > install app.
- No account required. The app is hosted free using GitHub Pages public repository hosting, subject to its limits and terms.

NEW FEATURES
Time-based greeting; rotating daily reflection prompts; difficult-day reflections; photo memories (one compressed JPEG per gift); On This Day; interactive blessing jar; light/dark/system themes; yearly printable booklet; recurring calendar reminder (.ics file); ordinary and password-protected backup exports; desktop navigation; update notification/check.

PRIVACY AND LIMITS
- Local storage keys are unchanged from v1.2. Entries are separate per device/browser; no cloud sync.
- Active entries are not encrypted; use your device lock. Optional AES-GCM encrypted backup exports use a password; losing the password means losing access to the backup. Regular JSON backups are plaintext. Do not upload backups to your public repository.
- Photos use limited browser storage; the app compresses them and reports errors without clearing unsaved text. Back up regularly. Some camera formats such as HEIC depend on browser decoding support.
- Calendar reminders require importing the downloaded .ics file into a compatible calendar app; notifications depend on calendar settings. There are no push notifications.
- Printing or Save as PDF depends on your platform's print dialog.
- Face ID, fingerprint/PIN app lock, full journal encryption, automatic sync and Tagalog translation are not included in this version.
- The JavaScript syntax was checked, and isolated Chromium UI tests with mocked storage passed for saving, migration, photos, theme, backup payload and mobile layout. Real HTTPS deployment, browser storage, offline caching, installation, encrypted file export/import and printing need testing on actual devices.
