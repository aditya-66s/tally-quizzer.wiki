<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Using Tally on more than one computer

Turn on sync in **Settings → Sync** (or on the first-run screen, under **Already use Tally on another computer?**). Each computer keeps its own copy of your data and syncs it, so Tally can run on two computers at once and still works offline.

- **Google Drive:** sign in with Google. Tally makes one folder in your Drive, `Tally sync`, and can only see the files it made there. Nothing else in your Drive is visible to it.
- **A folder you already sync:** choose a folder inside Dropbox, OneDrive, iCloud Drive or Google Drive for desktop. Tally keeps its sync files in a `Tally sync` folder there and your sync app moves them between computers.

When sync happens:

- When Tally opens, and before a quiz starts, it picks up newer progress from your other computers.
- After you finish or leave a quiz, every few minutes while you are not in a quiz, and when Tally closes, it saves your progress.
- **Sync now** does both at any time.

If both computers changed since they last synced, Tally asks what to do. **Combine both** keeps every quiz and attempt from both computers and numbers attempts by when they were finished. You can also keep either copy as it is. Tally backs up your data before it replaces anything (these backups are labelled **Before syncing**), and **Restore an earlier copy** brings back one of the last ten synced copies.

Your settings, such as theme and AI keys, stay on each computer and are never synced. Study files are synced only if you turn on **Include study material files**. Stopping sync keeps your data on this computer and leaves the sync folder as it is.

You can still move to a new computer by hand: copy the `Tally Data` folder across (or export your data and restore it there), install Tally, and choose that folder on the first screen. Tally offers **Use this existing data**.

> Don't put the `Tally Data` folder itself inside a synced folder. Use **Settings → Sync** instead, which is safe while Tally is open on more than one computer.

## Backups

- Tally backs up `userdata.sqlite` into `backups/` every time it starts, before opening it with a new version, and before deleting a module or quiz, restoring, or moving your data. The latest ten are kept. Every copy is checked with SQLite's `PRAGMA integrity_check`.
- **Settings → Data → Export my data** saves a complete, consistent copy of your data wherever you choose. Keep one somewhere other than your data folder.
- **Settings → Data → Restore from file** replaces your data with an exported or backed-up file. Tally checks the file first and backs up your current data before replacing anything.
- **Settings → Data → Change data folder** switches to another data folder and leaves the current one as it is.
- **Settings → Data → Move data folder** copies your data to a new folder, verifies the copy, switches to it, and only then removes the old one.

Installing a new version of Tally, or uninstalling it, never touches your data folder.
