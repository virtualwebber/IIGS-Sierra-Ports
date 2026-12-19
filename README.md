# Apple IIGS ports of Sierra adventures

Personal fan projects that bring two Sierra On-Line adventure games to the Apple IIGS. Sierra never released
either game for the IIGS. Both were developed and tested in the [GSplus](https://github.com/digarok/gsplus)
emulator.

| Game | How it works | Where it is | Disk |
|---|---|---|---|
| Manhunter 2: San Francisco (1989, AGI) | The DOS game data runs on Sierra's own IIGS AGI interpreter from Manhunter: New York | Boots and plays through. The PC sound is converted to IIGS music. Parked | `ManHunter2-SF-IIGS-v0.1.po` |
| Space Quest III (1989, SCI) | SCI-IIGS, a new SCI0 interpreter written from scratch in 65816 assembly | Early playable version 0.1: the full opening (with the MT-32 version of the intro music), then the start of the game in the junk freighter, with walking, typed commands, menus, saved games and AdLib-style music | `SQ3-IIGS-v0.1.po` |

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

Sierra never made an SCI interpreter for the IIGS, so this one is new: about 22,000 lines of 65816 assembly
(Merlin 32), aimed at SCI0 games (320×200, 16 colours) on a IIGS running at 8 MHz. It reads the game's original
`RESOURCE.MAP` and `RESOURCE.00n` files. The engine includes:

- **Resources:** LZW and Huffman decompression.
- **Pictures:** vector pictures with Sierra's line, fill and brush behaviour.
- **Sprites:** views, with priority and clipping, and actors walking around the room.
- **Scripts:** the SCI script interpreter and the kernel calls the opening and first room use.
- **Text and windows:** text, fonts and windows, including the About box.
- **Text parser:** typed commands such as "look at ship", with the game's own vocabulary and grammar.
- **Input:** the keyboard and the mouse, with a mouse pointer and click to walk.
- **Menus:** the pull-down menu bar, with IIGS-style shortcuts (for example `<Shift> 5` to save, as in
  Sierra's own IIGS games).
- **Saved games:** save, restore and restart, stored on the ProDOS disk.
- **Music and sound:** SCI0 music and sound effects, with the AdLib (OPL2) instruments converted to wavetables
  for the IIGS's Ensoniq sound chip.
- **MT-32 music:** the intro theme plays its Roland MT-32 parts, the richer version, on sampled instruments: each
  MT-32 instrument the song uses was recorded from an MT-32 emulation, then played back by the Ensoniq chip with
  its attack, loop, loudness curve and release, 15 voices at once.

Each part was checked against a PC reference model of the original interpreter and against Sierra's DOS
interpreter, so the game behaves as it does on the PC.

| Title screen | Junk freighter |
|---|---|
| ![Space Quest III title drawn by SCI-IIGS](images/sq3-title-gsplus.png) | ![Space Quest III junk freighter drawn by SCI-IIGS](images/sq3-freighter-gsplus.png) |

| The scanner | Roger in the junk bay |
|---|---|
| ![Space Quest III intro: the scanner scene](images/sq3-scanner-gsplus.png) | ![Space Quest III intro: Roger's escape pod in the junk bay](images/sq3-junkbay-gsplus.png) |

**Status:** early playable version 0.1. The opening and
the junk freighter play. Pictures take about 1.2 seconds each to draw at 8 MHz, so the opening runs slower
than on the PC.

**Next:** faster drawing and animation, the MT-32 music for the rest of the game, the rest of the game room
by room, and testing on a real IIGS.

## Running the disks

Both disks are ProDOS hard-disk images (`.po`) that boot straight into the game.

1. In GSplus, open the configuration menu (F4) and set a ROM 03 file you own.
2. Mount the disk as slot 7, drive 1. In the config file, that line is `s7d1 = <path to the .po>`.
3. For Space Quest III, set the speed to 8 MHz (`g_zip_speed_mhz = 8`), like an accelerated IIGS.
4. Restart the emulated IIGS.

In Space Quest III, press Esc for the menu bar, Enter to skip the opening, and type commands at the prompt.
Saved games go in the game's folder on the disk.

## Credits and references

- **MT-32 reference:** the Roland MT-32 versions of the Space Quest III music and sound effects are compared using
  Quest Studios'
  [complete MIDI soundtracks](https://www.midimusicadventures.com/queststudios/midi-soundtracks/complete-soundtracks/):
  "Space Quest III: The Pirates Of Pestulon", the MT-32 version recorded directly from the game with Sierra's
  MT-32 driver by Tom Lewandowski (Quest Studios). Music by Bob Siebenberg; "Space Quest Theme" by Scott Murphy
  and Mark Crowe. Their [Roland MT-32 Resource Center](https://www.midimusicadventures.com/queststudios/mt32-resource/)
  was also a help.
- **MT-32 instruments:** sampled from [Munt](https://github.com/munt/munt), the MT-32 emulator, with Sierra's
  MT-32 start-up taken from Quest Studios' recording above.
- **Emulator:** development and testing in [GSplus](https://github.com/digarok/gsplus).

## Legal

This is a personal, non-commercial fan project. Space Quest III and Manhunter 2 belong to their rights holders.
The disk images contain Sierra's game data and interpreter and Apple's system files, and the Space Quest III
disk also contains instrument samples made from Roland MT-32 ROMs.
