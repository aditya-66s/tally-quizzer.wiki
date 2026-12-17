<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Installing

### Windows

1. Download `Tally-Setup-<version>.exe` and open it.
2. **The first time**, Windows SmartScreen may say *"Windows protected your PC"*. Tally is not signed with a paid code-signing certificate, so Windows doesn't recognise the publisher. Click **More info**, check that the app is `Tally-Setup-<version>.exe`, then click **Run anyway**.
3. The installer asks whether to install for you only, and **where to install Tally**. Choose a folder or keep the suggested one.
4. Tally adds a Start menu entry and a desktop shortcut.

To uninstall, use **Settings → Apps → Installed apps → Tally → Uninstall**. Uninstalling never deletes your data folder.

### macOS

1. Download the `.dmg` for your Mac (see the table above) and open it.
2. Drag **Tally** onto the **Applications** folder (or any other folder you prefer).
3. Open Tally from Applications. **The first time**, macOS will say *"Apple could not verify ‘Tally’ is free of malware"* (or *"Tally can’t be opened because Apple cannot check it for malicious software"*). Tally is signed ad hoc but not notarised, because notarisation needs a paid Apple developer account. Click **Done** (not **Move to Bin**).
4. Open **System Settings → Privacy & Security**. Scroll down to **Security**, where you'll see *"Tally was blocked to protect your Mac"*. Click **Open Anyway**, then confirm with **Open Anyway** again and enter your password or use Touch ID.
5. Tally opens. From now on it opens normally.

If macOS instead says the app *"is damaged and can’t be opened"*, the download was quarantined in a way the button above doesn't clear. Open **Terminal** and run the following, then open Tally again:

```bash
xattr -dr com.apple.quarantine /Applications/Tally.app
```

### Linux

1. Download `Tally-<version>-x86_64.AppImage`.
2. Make it executable: right-click → **Properties → Permissions → Allow executing file as program**, or in a terminal:

```bash
chmod +x Tally-*-x86_64.AppImage
```

3. Double-click it to run. AppImages need FUSE 2. If it doesn't start on Ubuntu 22.04 or later, install it:

```bash
sudo apt install libfuse2t64
```

(On Ubuntu 22.04 the package is called `libfuse2`.) To add Tally to your app launcher, use a tool such as AppImageLauncher or Gear Lever.

## First launch: choosing where your data lives

The first time Tally opens, it asks where to keep your data. The suggestion is `Documents/Tally Data`; **Choose another folder…** lets you pick anywhere else, such as a synced folder. Tally creates:

```text
Tally Data/
├── userdata.sqlite   ← everything: modules, quizzes (including the original CSV text), attempts, settings
├── quizzes/          ← readable copies of your quiz CSVs, by module (a convenience; safe to delete)
├── materials/        ← readable copies of the study files you add to modules (also safe to delete)
└── backups/          ← automatic backups, the latest ten
```

If the folder you choose already contains Tally data, for example a folder you copied or synced from another computer, Tally recognises it and offers **Use this existing data**. It never overwrites existing data.

If the data folder isn't available when Tally starts (an unplugged drive, or a sync that hasn't finished), Tally shows a recovery screen with **Retry**, **Locate folder** and **Choose new location**. It never quietly starts again with an empty database.

Only the path to your data folder is stored outside it, in a small `config.json` in Tally's settings folder. Nothing you create is stored in the installation folder.

## Updating

Tally never updates itself without asking, and it makes no network requests on its own, except to show a quiz image that is a web address.

- **Settings → About → Check for updates** asks GitHub for the latest release of [aditya-66s/tally-quizzer](https://github.com/aditya-66s/tally-quizzer/releases), only when you click it. If there is a newer version, Tally shows what changed. You can also turn on **Check for updates when Tally starts** (off by default).
- **Click Update now.** Tally downloads the update, checks it and shows **Restart and update** when it is ready. Tally then closes, puts the new version in place and opens again; no installer to run. If you close Tally instead, it installs on the way out. This works on Windows, on a Mac, and from the Linux AppImage.
- **Windows and Linux:** the download is checked against the SHA-512 in the release's `latest.yml`.
- **macOS:** Apple's updater only replaces apps signed with a paid Developer ID certificate, and Tally's Mac builds are ad-hoc signed, so Tally does it itself. It downloads the app as a `.zip`, checks it against the release's SHA-512, unpacks it next to Tally and checks the new app's signature, identity and version. Once Tally has quit, it swaps the two and opens the new one. This needs Tally to be in a folder your account can change, such as Applications. Run from the disk image, or where it can't, Tally offers the `.dmg` instead: drag the new Tally into Applications and choose **Replace**. Mac copies older than 1.6.2 can't update themselves, so install 1.6.2 or later by hand once.
- **Coming from an older copy:** builds released before this change check the original project (`A1-X1/tally-quizzer`), not this one. Install one release from this repository by hand; from then on it checks here and updates itself.
- While an update downloads, the updater may reach only this repository's release files on github.com (and GitHub's download servers it redirects to). At any other time those requests are blocked like every other.
- Your data folder is never touched by installing. The first time a new version opens your data, Tally runs a **pre-upgrade check**: it saves a verified copy of `userdata.sqlite` to `backups/` (named `…-pre-upgrade.sqlite`), then updates the database for the new version if needed. If that update fails, Tally puts the copy back and leaves your data exactly as it was.
- A database written by a newer version of Tally is never opened by an older one; Tally asks you to update instead.
