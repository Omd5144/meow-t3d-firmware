<div align="center">

# MEOW for T3D

### A $60 player, reborn. Half-second boot. Lyrics in five scripts. Built from a logger and stubbornness.

**Custom FreeRTOS firmware for the F.Audio T3D** — a complete music player written from scratch
for the NXP i.MX RT1052, replacing the stock UI entirely.

![Boot](gifs/boot.gif)

*Splash to library: ~0.5 seconds, measured frame by frame.*

</div>

---

## TL;DR — how this happened

The T3D shipped with a slow, plain stock player and no public firmware, no SDK, no source,
no documentation. So we reverse engineered it the slow way:

1. **Opened the unit.** RT1052 (Cortex-M7), 32 MiB SDRAM, 4 MiB SPI NOR flash,
   240×320 IPS touch, dual ES9318C DACs, AXP173 power management. No debug header,
   no published pinout.
2. **Built a logger first.** Before any player existed, a tiny probe firmware whose only job
   was to talk: dump registers, walk the flash, identify the display controller, touch,
   buttons, DAC clock tree and power rails, and report everything over serial.
   Every unknown got measured, not guessed.
3. **Decoded the stock update container** so a custom image could install through the
   stock player's own updater — and, more importantly, so there was always a way back.
4. **Wrote a recovery bootloader** (now V37) that lives beside the app: hold the buttons,
   get a USB drive, drop a UF2, recover. Tested by deliberately breaking things.
5. **Then the player itself**, on FreeRTOS: library indexing that feels instant,
   gapless-leaning playback, cover art, synced lyrics, search — in a fraction of the RAM
   the stock firmware used. 98+ builds to get here. Every claim in this README was
   verified on real hardware, not in a simulator.

No source code is published. Releases are binaries only.

---

## In motion

| Library → Now Playing | Synced lyrics | Queue scroll | Search |
|---|---|---|---|
| ![Library](gifs/library-to-now-playing.gif) | ![Lyrics](gifs/synced-lyrics.gif) | ![Queue](gifs/queue-scroll.gif) | ![Search](gifs/search-typing.gif) |

## Screenshots

| Library | Songs | Collections | Queue |
|---|---|---|---|
| ![Library](screenshots/01-library.png) | ![Songs](screenshots/02-songs.png) | ![Collections](screenshots/21-collections.png) | ![Queue](screenshots/04-queue.png) |

| Now Playing | Now Playing (full-bleed art) | No embedded artwork | Spectrum |
|---|---|---|---|
| ![Now Playing](screenshots/18-now-playing-505.png) | ![Full-bleed](screenshots/17-now-playing-fullbleed.png) | ![No art](screenshots/08-now-playing-no-art.png) | ![Spectrum](screenshots/16-spectrum.png) |

| Search | Search results | Artists | Track info |
|---|---|---|---|
| ![Search](screenshots/22-search-keyboard.png) | ![Results](screenshots/06-search-results.png) | ![Artists](screenshots/03-artists.png) | ![Track info](screenshots/15-track-info.png) |

### Lyrics in five scripts

Synced lyrics render English, Arabic (right-to-left), Devanagari, Spanish and Turkish
diacritics — on a 240×320 screen driven by a microcontroller.

| English | Arabic | Devanagari | Spanish | Turkish |
|---|---|---|---|---|
| ![English](screenshots/19-lyrics-english.png) | ![Arabic](screenshots/23-lyrics-arabic.png) | ![Devanagari](screenshots/20-lyrics-devanagari.png) | ![Spanish](screenshots/24-lyrics-spanish.png) | ![Turkish](screenshots/25-lyrics-turkish.png) |

| Display settings | Playback settings | About |
|---|---|---|
| ![Display](screenshots/12-display-settings.png) | ![Playback](screenshots/13-playback-settings.png) | ![About](screenshots/14-about.png) |

---

## Features

- **~0.5 s boot** from splash to a usable library
- Instant library: Songs, Albums, Artists, Playlists, Cover Flow, Collections
  (Favorites / Recent / All songs / Folders), Queue
- Full-bleed cover art Now Playing, seek, shuffle, repeat
- **Synced lyrics** with multi-script rendering (Latin, Arabic RTL, Devanagari, diacritics)
- On-device **search** with a touch keyboard and live hit count
- Local playback up to **24-bit / 192 kHz** (44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz)
- Track info page: format, rate, duration, seek support
- Display, sound and playback settings; battery voltage readout
- **V37 recovery bootloader**: button-combo USB recovery with UF2 images,
  including a stock-player restore image
- Offline-first: your music, your card, no account, no cloud

## Hardware

| | |
|---|---|
| SoC | NXP i.MX RT1052, Cortex-M7 |
| RAM | 32 MiB SDRAM |
| Flash | 4 MiB SPI NOR |
| Display | 240 × 320 IPS, capacitive touch |
| DAC | Dual ES9318C |
| Power | AXP173 PMIC, 1500 mAh cell |
| Storage | microSD (FAT32) |

---

## Install

> **Read this whole section before installing.** Firmware updates are not risk-free.
> An interrupted first-time update can damage the original loader before recovery
> is available. The V37 recovery baseline is reported working on the developer's unit;
> the combined v9.9.1 + V37 package is an offline-verified candidate and has not been
> bench tested as a combined image on every retail revision. Offline checks are not a
> guarantee of compatibility with your unit.

### Compatibility

This release is tied to the reference T3D hardware and the stock v6.8 update container.
Do **not** install on a different F.Audio model, an alternative board revision, or a
device whose compatibility has not been established. T3, T3D and other variants are
**not** interchangeable.

### Files

Download the release ZIP from the [Releases](../../releases) page. It contains:

| File | Purpose | Size |
|---|---|---:|
| `meow-t3d-local-v9.9.1-v37.npg` | Combined player + V37 recovery; installs through the stock updater | 3,883,536 bytes |
| `meow-t3d-stock-v6.8-v37-restore.uf2` | Restores the stock player through V37 recovery | 8,323,072 bytes |

SHA-256:

```text
8df0106ddcdd85c27c410d9213518462225d95978804b632340e14d2cbc257e2  meow-t3d-local-v9.9.1-v37.npg
9650969f9320cdef8265f6c9a81c7bae381893f5c553c0ba7263802f8e5ba334  meow-t3d-stock-v6.8-v37-restore.uf2
```

The NPG and UF2 are different formats. **Do not rename one to the other's extension.**
The stock-return UF2 restores the stock player application and support files while
deliberately retaining the V37 recovery bootloader, so recovery stays available.
It is not a factory bootloader replacement or a full original flash dump.

### Before you start

1. Confirm your exact model and compatible stock firmware. Keep your own verified
   recovery option and the manufacturer firmware.
2. Back up the microSD card. Prefer a spare known-good FAT32 card for the first update.
3. Charge to at least 80%, use stable power, remove headphones during update and first boot.
4. Extract the ZIP on a PC and verify both hashes above. Do not copy the ZIP itself
   onto the card or the recovery drive.
5. If compatibility, the stock update route, or your backup recovery is uncertain, stop.
   The recovery drive is not a substitute for a hardware rescue method if the very
   first full NPG installation is interrupted.

Verify hashes — Windows PowerShell:

```powershell
Get-FileHash .\meow-t3d-local-v9.9.1-v37.npg -Algorithm SHA256
Get-FileHash .\meow-t3d-stock-v6.8-v37-restore.uf2 -Algorithm SHA256
```

Linux: `sha256sum <file>` · macOS: `shasum -a 256 <file>`

### First install (from the stock player)

1. Player off. Copy **only** `meow-t3d-local-v9.9.1-v37.npg` to the root of the spare
   card (not a subfolder). Remove any other firmware packages from that card.
   Keep the UF2 on the PC.
2. Insert the card and boot the stock player normally. Do not hold recovery buttons.
3. Open stock **System Settings → Firmware upgrade** and run its local update flow.
   If a file picker appears, select exactly the NPG. If the updater cannot find or
   accept it, or reports a model mismatch or error, **stop** — do not force it,
   rename it, or try the USB recovery drive for an NPG.
4. Confirm only if it identifies the correct device and firmware. From here:
   **do not press buttons, remove the card, or interrupt power.** Wait for the
   updater's own completion indication and reboot. A dark screen alone proves nothing.
5. After boot, check the MEOW startup screen and Library. In **Settings → About**,
   version should read `v9.9.1-local`. Check display, touch, buttons and library,
   then play a known file at low volume.
6. Remove the NPG from the card. Keep the stock-return UF2 backed up on your PC.

The custom player has no stock NPG updater; the stock menu is the intended first-install
path. If you already run a corrected V37 install, an app-only UF2 update is preferable
to rewriting the full NPG — ask the maintainer for the matching app-only image.

### Bootloader / startup screen

<div align="center">

![MEOW startup screen](screenshots/26-bootloader-startup.png)

*The MEOW startup screen. Splash to library takes about 0.5 seconds.*

</div>

### Enter V37 recovery

This path is for a player on which the **corrected V37 recovery is already installed**.

1. Turn the player **fully off**, not merely screen-off. Use the normal shutdown.
2. Hold the physical **NEXT + PREVIOUS** track buttons together and press **POWER**
   to start the player. Keep the track buttons held during startup until recovery begins.
3. Connect a known-good USB data cable to your computer. The recovery interface
   enumerates as **T3D Recovery** with the volume label **T3DRECOV**.
   Release the held buttons once recovery is established.
4. The recovery display shows connection and transfer progress. If the display is
   dark but the correct recovery drive appears, the drive is the important
   confirmation. If the normal music library appears instead, or no drive appears,
   recovery is not established; do not copy files to any unrelated USB drive.

The drive is a small virtual update volume, not your music SD card. **Never format
it**, run filesystem repair, create partitions, use a raw imaging tool, or drag the
NPG onto it. UF2 images only.

### Going back to stock

1. Verify the stock-return UF2's SHA-256 again on the PC.
2. Enter recovery as above. Confirm the volume label is **T3DRECOV**.
3. Copy `meow-t3d-stock-v6.8-v37-restore.uf2` onto that virtual drive **once**,
   as an ordinary file.
4. Wait patiently. Copy progress may pause while flash sectors are compared, erased,
   programmed and verified. A completed progress bar on the PC is not sufficient;
   wait for recovery's own completion. Do not eject or pull the cable mid-copy.
5. On success, recovery displays **DONE**, disconnects the drive by itself, and
   reboots (or asks for a manual power cycle after DONE). Release NEXT/PREV so the
   next boot selects the main app.
6. The stock v6.8 player should now boot. V37 recovery remains installed;
   NEXT + PREVIOUS + POWER still enters it.

If a copy is rejected or interrupted: if the drive stays mounted after the PC says
copying finished, recovery did not accept or finish the transfer; check the exact
hash and recovery version, then copy the same verified UF2 again. If the cable was
pulled mid-transfer and the unit still enters V37 recovery, re-enter and copy the
entire verified file once more. If the recovery drive never appears, do not format
anything or try unrelated firmware files. A dark screen with no USB device after a
failed first-time NPG install is a different class of failure; a UF2 cannot repair
a non-running recovery bootloader.

---

## Known issues

- **CD-ripped FLACs with a prepended ID3 tag** (common with Exact Audio Copy rips)
  can freeze playback: the file does not start with the `fLaC` marker. Stripping the
  ID3 tag from the file works around it; a parser fix is in progress. If you hit a
  file that will not play, please open an issue and, if you can, share the file.
- This is a one-person project. Updates land when they are bench-verified, not on a schedule.

## FAQ

**Is the source available?** No. Releases are binaries only.

**Will it work on my T3 / other F.Audio player?** Assume no. See Compatibility.

**Can I go back to stock?** Yes, with the included restore UF2 through V37 recovery.

**Something froze. What now?** Hold power to force off, reboot, and note the exact
file that caused it. Reports with the actual file attached get fixed fastest.

---

<div align="center">

*Built by hand, measured on the bench, named after a cat.*

**MEOW** · v9.9.1-local · V37 recovery

</div>
