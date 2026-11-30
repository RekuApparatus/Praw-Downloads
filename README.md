# Praw downloads

Praw is a Windows x64 desktop workspace for local AI and creative tools.

## Download updates

Open **[Releases](https://github.com/RekuApparatus/Praw-Downloads/releases)** and expand **Assets** on the newest release. The current release is **[Praw 0.2.1 beta](https://github.com/RekuApparatus/Praw-Downloads/releases/tag/v0.2.1-beta.1)**.

- **Praw-Offline-Updater.zip**: the complete update window for an existing installed Praw beta. Extract the whole ZIP before opening **Update Praw.exe**.
- **Praw-<version>.prawupdate**: the signed application update package. Use it with the update window.
- GitHub's automatic **Source code** downloads are not Praw installers.

These updates require an existing managed Praw beta installation. A first-time full installation is supplied separately; the updater is not a full installer.

## Install manually

1. Save work, choose **Quit Praw** from its tray icon, and close its engine windows.
2. Open **Update Praw.exe**, or open the update window from Praw Settings before quitting.
3. Choose the downloaded `.prawupdate` file. With GitHub support installed, you can instead choose **Check for updates**, then **Download update**.
4. Read the verified version and click **Install update** yourself. Open Praw when verification finishes.

Downloading never installs automatically. GitHub is contacted only when you request a check or download. Offline packages still work.

## Your work stays yours

Application updates preserve projects, Favorites, media, settings, model choices and loadouts. Shared model weights stay in their configured folder. Updating does not train models, change your production model or start saved jobs.

The updater verifies the Praw publisher signature and compatibility, keeps recovery snapshots, and offers recovery and rollback. Unknown modified application files are refused. Rollback explains its library/settings snapshot and first preserves current metadata in a separate recovery backup.

This repository distributes public packages and instructions. Personal projects, accounts, loadouts, model weights and the private signing key are not uploaded. GitHub hosting does not move local AI processing online.
