# Install Pocket Rocket for Brick Pro

## Before you start

- Use a **TrimUI Brick Pro with a working Knulli SD card**. Stock firmware and other handhelds are not verified.
- Back up the card before copying files. Keep your original samples and any existing Pocket Rocket install.
- The build was tested on an ARM64 Brick Pro with Python 3.12.8, pygame 2.5.2 and system FFmpeg; other Knulli images may differ.
- The instruments build is approximately 774 MiB to download and its instrument banks take about 864 MiB on the card. Leave additional room for projects and exports.

## First install

1. Open [Releases](https://github.com/ZootedandRebooted/Pocket-Rocket/releases). Choose [Pocket-Rocket-Brick-Pro.zip](https://github.com/ZootedandRebooted/Pocket-Rocket/releases/download/v1.0.0/Pocket-Rocket-Brick-Pro.zip) from Assets. Do not use GitHub’s automatic source archives. Download the matching checksum if you want to verify the transfer.
2. Unzip the download. You should see a `roms` folder. Copy it to the **root of the SD card**, merging folders. Do not replace the entire card or flash the ZIP.
3. Safely eject the card, put it back into the Brick Pro, then enter **Ports → Pocket Rocket**.
4. Connect the Brick Pro to Wi-Fi. The main ZIP already includes the wireless updater, with **Automatic updates: On** for new installations. No separate updater download is needed.
5. In **Instruments**, press **Y** to preview a sound and **A** to add it. Or start in **Sample Edit** with one of your own audio files.

## Automatic updates

Pocket Rocket checks for signed program updates in the background after startup. Once an update is downloaded, reopen the app to apply it. You can check manually in **Settings → Software Update → Check for updates**, or change the Automatic updates preference there. An open music session is not restarted.

## Updating an existing install

If **Settings → Software Update** is already available, use the in-app updater; you do not need the full ZIP again. Older installations without that option can add the small [one-time wireless setup](https://github.com/ZootedandRebooted/Pocket-Rocket/releases/tag/ota-stable), or merge the current full ZIP after saving, quitting and backing up the card. Keep existing Projects, Samples and other user folders.

The current main download includes the new stars and rocket backgrounds and **L1 → Pad Mutes** in both Grid and Arranger. Mutes are saved with your project.

## Compatibility and limits

Keep an untouched copy of older projects. Save any migrated project as a new copy. WAV stems are separate tracks from your Pocket Rocket song, not AI source separation. Procket Share is not included in this Brick Pro download.

## If Pocket Rocket does not start

Check that the launcher is in `roms/ports` and its `pocket-rocket` folder is beside it. Verify the download against the checksum, and confirm you're on the tested platform. If you need to revert, use your backup. Do not erase Projects or Samples.
