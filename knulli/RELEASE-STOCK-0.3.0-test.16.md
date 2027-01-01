# Stock TSP test.16 — selected upstream fixes

Experimental FAT32 copy-to-SD package for TrimUI Smart Pro TG5040.
Not an OS image or firmware update. Stable 0.2 remains unchanged.

## Changes

- Brings five selected fixes from upstream `slot-cfw/slot` `main` into the
  fork's `knulli-tsp` base, then merges that base into PR #5 without rebasing.
  Upstream's 3:2-only cleanup, bezel removal, libgrout RomM, test pruning,
  Android and PokeDaisy work are not included.
- Volume, mute, brightness and blue light keys now work on prompts, the
  keyboard and the clock, and blue light works on the Gamebit screen. Kid mode
  keeps its own brightness and blue light rules; volume and mute always work.
- DS colour correction shortcut no longer changes the GBA setting, and the DS
  quick menu hides its colour correction row.
- Fetch Box Art places the peeled label in the well of the cart's own shell.
  PS1 and PICO-8 keep the same label well and scale as test.15.
- The Gamebit game page stays on the game after you rename it.
- Lid, Power and volume inputs pass through while Menu is held.
- A POWER tap during a link session no longer ends the link.
- Development builds pack debug information; release binaries are unaffected.

## Preserved behavior and known limits

PCSX remains the default PS1 core. SwanStation remains Software, 1x, PGXP off,
with isolated cards and no states, quick states, automatic resume or rewind.
PICO-8 keeps local label extraction, exact-core-build states and cartdata;
rewind remains disabled. Pinned core binaries, metadata, source archives and
licences are carried forward unchanged from test.15. The frontend and web
assets are freshly built; see BUILD-INFO.json for the actual compiler and
source identity. This is not a reproducible-build claim.

**The reported TSP DualShock all-button loss remains unreproduced and unfixed.**
No handheld gameplay, sustained speed, audio, sleep/wake or power-button
acceptance follows from host tests. Early logo/recovery, startup volume,
automatic PS1 art and LEDs remain open. Stock still owns volume and system
power; the level-key change was not tested on the handheld. No device, SD
card, user game, Sony BIOS or private configuration is accessed or included
in this release.

RomM remains bounded to flat raw BIN/CUE/M3U closure. Abrupt interruption can
leave hidden payloads that block retry; no automatic scavenging is added.
Historical hardware observations and limits in test.15 still apply.

## Verification and installation

Read the attached VERIFICATION.json for actual completed checks, failures,
ignored external-core tests and scope. A successful cross-build is not
hardware acceptance.

Verify SHA256SUMS and extract into a fresh host folder. Confirm `Slot/Logs`
exists. Back up the powered-off card and retain test.15 for rollback. Copy the
package's Slot, Apps, System and trimui trees to the FAT32 root while preserving
games, BIOS, saves/cards/states, settings, custom artwork and splash. Never
replace a running executable. Safely eject and confirm the test.16 build label.

Test volume and brightness on the clock and keyboard, Menu-held Lid/Power,
then both PS1 cores/modes, physical sticks/buttons and PICO labels/states.
Hold Menu for one second to exit Input Test. Do not format valuable cards or
erase settings to troubleshoot. This release does not install itself or
promote the experimental branch to stable.
