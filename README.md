# Apple IIGS ports of Sierra adventures

Personal fan projects that bring two Sierra On-Line adventure games to the Apple IIGS. Sierra never released
either game for the IIGS. Both were developed and tested in the [GSplus](https://github.com/digarok/gsplus)
emulator.

| Game | How it works | Where it is | Disk |
|---|---|---|---|
| Manhunter 2: San Francisco (1989, AGI) | The DOS game data runs on Sierra's own IIGS AGI interpreter from Manhunter: New York | Boots and plays through. The PC sound is converted to IIGS music. Parked | Unreleased |
| Space Quest III (1989, SCI) | SCI-IIGS, a new SCI0 interpreter written from scratch in 65816 assembly | The full opening runs, from the Sierra logo through the junk freighter, with AdLib-style music on the Ensoniq chip | Unreleased |

## Manhunter 2: San Francisco

Sierra released Manhunter: New York for the IIGS, but not the San Francisco sequel. Sierra's AGI interpreter
keeps the game data separate from the engine, so the San Francisco DOS data was repacked for the New York
interpreter: the files were renamed to its game ID, the ID was patched, and the PC's 3-voice sound was
converted to IIGS MIDI sequences played on New York's sampled instruments.

![Manhunter 2: San Francisco title screen on the IIGS](images/mh2-title-gsplus.png)

| Opening | First street scene |
|---|---|
| ![Manhunter 2 opening on the IIGS](images/mh2-opening-gsplus.png) | ![Manhunter 2 street scene on the IIGS](images/mh2-street-gsplus.png) |

## Space Quest III: the SCI-IIGS engine

Sierra never made an SCI interpreter for the IIGS, so this one is new: about 15,000 lines of 65816 assembly
(Merlin 32), aimed at SCI0 games (320×200, 16 colours) on a IIGS running at 8 MHz. It reads the game's original
`RESOURCE.MAP` and `RESOURCE.00n` files. The engine includes:

- **Resources:** LZW and Huffman decompression.
- **Pictures:** vector pictures with Sierra's line, fill and brush behaviour.
- **Sprites:** views, with priority and clipping.
- **Scripts:** the SCI script interpreter and the kernel calls the intro uses.
- **Text and windows:** text, fonts and windows.
- **Music:** SCI0 music, with the AdLib (OPL2) instruments converted to wavetables for the IIGS's Ensoniq
  sound chip.

Each part was checked against a PC reference model of the original interpreter.

| Title screen | Junk freighter |
|---|---|
| ![Space Quest III title drawn by SCI-IIGS](images/sq3-title-gsplus.png) | ![Space Quest III junk freighter drawn by SCI-IIGS](images/sq3-freighter-gsplus.png) |

| The scanner | Roger in the junk bay |
|---|---|
| ![Space Quest III intro: the scanner scene](images/sq3-scanner-gsplus.png) | ![Space Quest III intro: Roger's escape pod in the junk bay](images/sq3-junkbay-gsplus.png) |

**Next:** the game itself, which needs the text parser, input, walking and saved games.

## Running the disks

Both disks are ProDOS hard-disk images (`.po`) that boot straight into the game.

1. In GSplus, open the configuration menu (F4) and set a ROM 03 file you own.
2. Mount the disk as slot 7, drive 1. In the config file, that line is `s7d1 = <path to the .po>`.
3. For Space Quest III, set the speed to 8 MHz (`g_zip_speed_mhz = 8`), like an accelerated IIGS.
4. Restart the emulated IIGS.

## Legal

This is a personal, non-commercial fan project. Space Quest III and Manhunter 2 belong to their rights holders.
The disk images contain Sierra's game data and interpreter and Apple's system files. 
