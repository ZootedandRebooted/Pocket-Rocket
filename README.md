<p align="center">
  <img src="assets/grid.png" width="720" alt="Pocket Rocket Grid with the four-bar City Lights drum, bass and keys pattern">
</p>

# Pocket Rocket

**Small machine. Big beats.** A portable beatmaking workstation built by WaveGod / TechMasterFlex.

[Release and downloads](https://github.com/ZootedandRebooted/Pocket-Rocket/releases/tag/v1.0.0) · [Color quick-start guide (PDF)](Pocket-Rocket-Quick-Start.pdf) · [Install guide](INSTALL.md) · [Screenshots](#screenshots)

## Automatic updates included

The main **Pocket-Rocket-Brick-Pro.zip** now includes the wireless updater, the latest rocket backgrounds, and **L1 → Pad Mutes** in Grid and Arranger. New users install that one ZIP; no extra updater setup is needed.

Connect the Brick Pro to Wi-Fi and open Pocket Rocket. **Automatic updates** starts **On** for new installations. Future signed updates download in the background; reopen Pocket Rocket after a download to apply them. You can also use **Settings → Software Update → Check for updates**.

Already installed an older copy without Software Update? Use the small [one-time wireless setup](https://github.com/ZootedandRebooted/Pocket-Rocket/releases/tag/ota-stable). Your projects, samples, recordings and instruments stay on the card.

## Make the whole beat on the handheld

- **Chop.** Import wirelessly, then trim and fade directly on the waveform. Press **A** to set a slice at the cursor or playhead, **X** to hear from the point through the end, or **R2** to select the next chop.
- **Send to pads.** Press **START** to send new chops to empty pads, or **Y** to review destinations for a new sample. Chops keep a link to the original. Reopen an assigned pad to adjust its boundaries; **Y** shows only its own pad. In Extract, **Mute Group → Auto** groups related chops so they cut each other off.
- **Build.** Draw or record in Grid. In overdub, press **B** to erase the note under the cursor. **L1 → Clear Pad Notes** works without stopping playback. **Ghost Notes** is also in Grid Options.
- **Arrange and mix.** Use **L1 → Move Sequence** to reorder sections, or **Show Sequences Only** to hide track lanes. Copy or delete a placement by starting bar; paste only into free space. Repeated placements still share their source notes.
- **Tighten the timing.** Hold **L1 → Quantize & Swing → Apply to Row**. Grid edits the selected row in the current sequence. Arranger edits that row across placed sequences; repeated placements still share their notes.
- **Share.** Import samples, export WAV or stems, share videos, and mirror the screen wirelessly.

Pocket Rocket runs its own audio engine. This repository is for the download, documentation, and media; it does not contain Pocket Rocket’s implementation source.

**Screen share wirelessly.** Open Screen Mirror on the Brick and scan the QR code. Tap **Enable audio** in the browser to hear Pocket Rocket playback. The viewer has no microphone access or remote controls.

**Play a Bluetooth MIDI keyboard.** Turn on Bluetooth in Knulli, then open **Bluetooth MIDI** from the workspace options. Pick an instrument track and arm overdub to record notes, including velocity and hold length. The Korg nanoKEY Studio was tested; M-VAVE FM1 hasn’t been verified.

**Resume a beat.** Working-session autosave restores edits after a normal exit without overwriting your named save.

**Name your project.** Choose **Projects → Save**, enter a name, and press **START**. Keep the current name to update it, or enter a different name to keep the original.

## Screenshots

Pocket Rocket screens from test and demo projects. The QR codes shown are examples, not active sessions.

| Sample Edit | Grid |
| :---: | :---: |
| <img src="assets/sample-edit.png" width="460" alt="Sample Edit: 96 BPM and C major, with editable slice and fade markers"> | <img src="assets/grid.png" width="460" alt="Grid: notes and pads arranged in a sequencer"> |

| Arranger | Mixer |
| :---: | :---: |
| <img src="assets/arranger.png" width="460" alt="Arranger: sequence-only view with Intro and two separately labeled Hook placements"> | <img src="assets/mixer.png" width="460" alt="Mixer: pad channels, faders, pan and master"> |

| Extract with Auto Mute Group | Choose a sequence placement |
| :---: | :---: |
| <img src="assets/extract-auto.png" width="460" alt="Four new chops ready to assign with Mute Group Auto"> | <img src="assets/arranger-placements.png" width="460" alt="Delete Sequence Placement distinguishes Hook at bar 5 and bar 9"> |

| Edit an assigned pad | Quantize & Swing |
| :---: | :---: |
| <img src="assets/assigned-pad.png" width="460" alt="Assigned chop review shows only its actual destination pad"> | <img src="assets/row-timing.png" width="460" alt="Quantize and Swing options and Apply to Row"> |

| Home menu | Export stems wirelessly |
| :---: | :---: |
| <img src="assets/menu.png" width="460" alt="Main menu with eight tiles including Instruments and Projects"> | <img src="assets/export.png" width="460" alt="Export screen for stereo WAV and stems"> |


| Import wirelessly | Screen share wirelessly |
| :---: | :---: |
| <img src="assets/import-wirelessly.png" width="460" alt="Wireless Import setup showing a demo QR code"> | <img src="assets/screen-share-wirelessly.png" width="460" alt="Screen Mirror setup showing a demo QR code"> |

## Install

1. **Back up your SD card first.** See the install guide for the tested setup.
2. On [Release and downloads](https://github.com/ZootedandRebooted/Pocket-Rocket/releases/tag/v1.0.0), use the named **Pocket Rocket** ZIP under Assets, not GitHub's automatic “Source code” links.
3. Unzip it. Merge its `roms` folder onto the root of your SD card, without deleting any existing folders. If you're already running Pocket Rocket, keep your current build and project backups before installing this release.
4. Safely eject the card, put it back in the Brick Pro, and open **Ports → Pocket Rocket**.

[Read the full install guide](INSTALL.md)

Pocket Rocket is an independent project. It is not affiliated with or endorsed by TRIMUI, Akai Professional, or inMusic.

## Beat FX

Each pad is a track: 128 pad tracks across eight banks of 16, plus instrument tracks.

Choose from 24 original, tempo-synced patterns: tape slowdowns, stutters, gates, reverse, echo, and more. Insert one on a pad, instrument, or Master and adjust Mix, Rate, and Intensity. Henry's nine effects are also included with their original controls.

[![Pocket Rocket Beat FX with all 24 rounded tiles and the Snap Stutter preview](assets/beat-fx.png)](assets/beat-fx.png)

## Support

Having a problem or found a bug? Email us at [admin@thesoundfactorynj.com](mailto:admin@thesoundfactorynj.com).
