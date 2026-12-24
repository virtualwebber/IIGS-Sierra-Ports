# Apple IIGS ports of Sierra adventures

Personal fan projects that bring Sierra On-Line adventure games to the Apple IIGS. Sierra never released
these games for the IIGS. They are developed and tested in the [GSplus](https://github.com/digarok/gsplus)
emulator.

| Game | How it works | Where it is | Minimum spec | Disk |
| --- | --- | --- | --- | --- |
| Manhunter 2: San Francisco (1989, AGI) | The DOS game data runs on Sierra's own IIGS AGI interpreter from Manhunter: New York | Version 0.1: boots and plays through. The PC sound is converted to IIGS music, with some of New York's own IIGS sound effects, and the menus show the IIGS keys. Parked | Stock IIGS (2.8 MHz), 512K RAM*, hard disk | `ManHunter2-SF-IIGS-v0.1.po` |
| Space Quest III (1989, SCI) | SCI-IIGS, a new SCI0 interpreter written from scratch in 65816 assembly | Early playable version 0.32: the full opening with its MT-32 music and effects, then the junk freighter, with walking, typed commands, menus, music from the AdLib version and saved games; Sierra's picture transitions, faster drawing and animation, Sierra's own digital recordings for nine effects, and quitting back to the IIGS | 8 MHz, 1 MB RAM, hard disk | `SQ3-IIGS-v0.32.po` |
| King's Quest IV (1988, SCI) | The same SCI-IIGS engine | Early version 0.22: boots, the title and the opening play through to Rosella on the beach, with the music from Sierra's own IIGS version; inventory items have descriptions, and skin and brown no longer clash; no longer stops when Lolotte's goons appear; faster animation when several characters move | 8 MHz, 1 MB RAM, hard disk | `KQ4-SCI-IIGS-v0.22.po` |
| King's Quest I (1990, SCI remake) | The same SCI-IIGS engine | First version 0.1: boots to its title screen and starts the game; the music is AdLib based for the moment | 8 MHz, 1 MB RAM, hard disk | `KQ1-SCI-IIGS-v0.1.po` |
| Space Quest I: The Sarien Encounter, enhanced (1991, SCI1 VGA) | SCI1-IIGS, a new SCI1 (256-colour VGA) engine, a fork of SCI-IIGS, aimed at a 12 MHz IIGS with 4 MB | A playable demo: the whole intro with its MT-32 theme, then Roger walking the Arcada's first rooms with the mouse, icon bar, inventory and saved games; room 4 has its music and effects | 12 MHz, 4 MB RAM (tested) | `SQ1Enh_IIGS_Demo.po` |

Each game has its own folder: [ManHunter2](ManHunter2), [SpaceQuest3](SpaceQuest3), [KingsQuest4](KingsQuest4),
[KingsQuest1](KingsQuest1) and [SpaceQuest1Enhanced](SpaceQuest1Enhanced), with the disk image, the changelog (`CHANGELOG.md`) and pictures.

## Manhunter 2: San Francisco

Sierra released Manhunter: New York for the IIGS, but not the San Francisco sequel. Sierra's AGI interpreter
keeps the game data separate from the engine, so the San Francisco DOS data was repacked for the New York
interpreter: the files were renamed to its game ID, the ID was patched, and the PC's 3-voice sound was
converted to IIGS MIDI sequences played on New York's sampled instruments. Two effects (the most used one and
the flying orbs) use New York's own recorded IIGS samples. The menus and help show the IIGS keys, as in New
York (`<Shift> 5` to save).

![Manhunter 2: San Francisco title screen on the IIGS](ManHunter2/images/mh2-title-gsplus.png)

| Opening | First street scene |
| --- | --- |
| ![Manhunter 2 opening on the IIGS](ManHunter2/images/mh2-opening-gsplus.png) | ![Manhunter 2 street scene on the IIGS](ManHunter2/images/mh2-street-gsplus.png) |

## Space Quest III: the SCI-IIGS engine

Sierra never made an SCI interpreter for the IIGS, so this one is new: about 26,000 lines of 65816 assembly
(Merlin 32), aimed at SCI0 games (320×200, 16 colours) on a IIGS running at 8 MHz. It reads the game's original
`RESOURCE.MAP` and `RESOURCE.00n` files. The engine includes:

- **Resources:** LZW and Huffman decompression.
- **Pictures:** vector pictures with Sierra's line, fill and brush behaviour, shown with Sierra's transitions
  (wipes, shutters, dissolves, the box opening from the centre).
- **Sprites:** views, with priority and clipping, and actors walking around the room.
- **Scripts:** the SCI script interpreter and the kernel calls the games use so far.
- **Text and windows:** text, fonts and windows, including the About box.
- **Text parser:** typed commands such as "look at ship", with the game's own vocabulary and grammar.
- **Input:** the keyboard and the mouse, with a mouse pointer and click to walk.
- **Menus:** the pull-down menu bar, with IIGS-style shortcuts (for example `<Shift> 5` to save, as in
  Sierra's own IIGS games).
- **Saved games:** save, restore and restart, through Apple's standard file dialogs (any folder or disk).
- **Music and sound:** SCI0 music and sound effects, with the AdLib (OPL2) instruments converted to wavetables
  for the IIGS's Ensoniq sound chip.
- **MT-32 music:** the opening's music and effects play their Roland MT-32 parts on instruments sampled from an
  MT-32 emulation.
- **Digital sound:** the opening's digitized effect plays alongside the music.

Each part was checked against a PC reference model of the original interpreter and against Sierra's DOS
interpreter, so the game behaves as it does on the PC.

| Title screen | Junk freighter |
| --- | --- |
| ![Space Quest III title drawn by SCI-IIGS](SpaceQuest3/images/sq3-title-gsplus.png) | ![Space Quest III junk freighter drawn by SCI-IIGS](SpaceQuest3/images/sq3-freighter-gsplus.png) |

| The scanner | Roger in the junk bay |
| --- | --- |
| ![Space Quest III intro: the scanner scene](SpaceQuest3/images/sq3-scanner-gsplus.png) | ![Space Quest III intro: Roger's escape pod in the junk bay](SpaceQuest3/images/sq3-junkbay-gsplus.png) |

**Status:** early playable version 0.32. The opening and the junk freighter play, the MT-32 music and effects have
been checked one by one against a real MT-32 (emulated), and quitting returns to the IIGS. Version 0.3 plays
Sierra's own digital recordings for nine sound effects and makes light grey a step darker; 0.31 speeds up
animation. Version 0.32 understands typed commands again (0.3 and 0.31 did not), runs in 1 MB with the full MT-32
music, fixes a freeze after about 18 minutes, and brings sound back in step with the DOS version: a sound that is
interrupted carries on afterwards. It also removes clicks and crackles heard on a real IIGS. Known issue: the music
of the message after Roger dies still crackles on a real IIGS. Pictures take about 1.2
seconds each to draw at 8 MHz, so the opening runs slower than on the PC.

## King's Quest IV

King's Quest IV: The Perils of Rosella runs on the same SCI-IIGS engine as Space Quest III, from the DOS game's
own resource files. The copy-protection question is skipped, and saving and restoring use Apple's standard file
dialogs, as in Space Quest III. The music is Sierra's own IIGS version of King's Quest IV (the AGI one), played
the way that version's interpreter and Apple's Note Synthesizer play it.

Two things go beyond Sierra's SCI version, after a playtester's feedback. Looking at an inventory item shows a
description under its name and picture, taken from Sierra's IIGS version (the SCI version shows only the
picture). Skin is a little lighter and brown a little darker than the standard EGA colours, so they no longer
clash.

| Title screen | The throne room |
| --- | --- |
| ![King's Quest IV title drawn by SCI-IIGS](KingsQuest4/images/kq4-title-gsplus.png) | ![King's Quest IV opening: the throne room](KingsQuest4/images/kq4-opening-gsplus.png) |

| King Graham's bedside | Rosella on the beach |
| --- | --- |
| ![King's Quest IV opening: King Graham's bedside](KingsQuest4/images/kq4-bedside-gsplus.png) | ![King's Quest IV: Rosella on the beach in Tamir](KingsQuest4/images/kq4-beach-gsplus.png) |

**Status:** early version 0.22. The game boots and the opening plays through to Rosella on the beach, with Sierra's
IIGS music. Characters behind a text box or menu now stay drawn when it closes. Version 0.21 fixes a stop when
Lolotte's goons appear, found by a playtester; 0.22 keeps characters moving at speed when several are on screen.

## King's Quest I

King's Quest I: Quest for the Crown, the 1990 SCI remake (version 1.000.051), on the same SCI-IIGS engine. The music
is AdLib based for the moment.

| Title screen | The opening: the castle of Daventry |
| --- | --- |
| ![King's Quest I title screen drawn by SCI-IIGS](KingsQuest1/images/kq1-title-gsplus.png) | ![King's Quest I opening: the castle of Daventry](KingsQuest1/images/kq1-opening.png) |

The title screen is from the IIGS build in GSplus. The castle is drawn by the project's PC reference interpreter
from King's Quest I's own data.

**Status:** first version 0.1. The game boots to its title screen (Introduction, Begin Game, Credits, Continue
Game), and Begin Game starts the game. The music is AdLib based for the moment.

## Space Quest I enhanced (VGA): a playable demo of the SCI1 engine

Space Quest I: The Sarien Encounter, Sierra's 1991 VGA remake, is an SCI1 game: 256 colours, icons and the mouse
instead of typing. Sierra never made an SCI1 interpreter for the IIGS either, so this needs a second new engine,
SCI1-IIGS, aimed at a 12 MHz IIGS with 4 MB. It runs the DOS game's own resource files; each room's 256 colours
are fitted to the IIGS's super hi-res (16 palettes of 16 colours) by a plan made on the PC.

The disk plays the whole intro, with SQ1's theme as the MT-32 plays it, streamed from disk. Click during the intro
for Sierra's skip dialog. Then Roger walks the Arcada's first rooms: click to walk (with Sierra's own path-finding),
move the pointer to the top of the screen for the icon bar, and use the inventory, the control panel and saved
games (Apple's standard file dialogs). The room where the countdown starts has its music and sound effects; the
other rooms are silent for now.

| The Sarien Encounter | Roger Wilco in |
| --- | --- |
| ![Space Quest I on the IIGS: The Sarien Encounter](SpaceQuest1Enhanced/images/sq1-demo-sarien-gsplus.png) | ![Space Quest I on the IIGS: Roger Wilco in](SpaceQuest1Enhanced/images/sq1-demo-roger-gsplus.png) |

![Space Quest I on the IIGS: the self-destruct countdown starts on the Arcada](SpaceQuest1Enhanced/images/sq1-room4-countdown-gsplus.png)

**Status:** playable demo. The intro and the first rooms play; music and sound beyond the intro and that room, and
more speed for the intro's busiest scenes, come next. Set GSplus to 12 MHz and 4 MB for it.

## Minimum specs

What each disk is built for. Everything is tested in GSplus with a ROM 03; real hardware is not tested yet.

| Game | CPU | Memory | Storage |
| --- | --- | --- | --- |
| Manhunter 2: San Francisco | A stock IIGS (2.8 MHz) | 512K RAM* | A hard disk or 32 MB image (CFFA, BlueSCSI, emulator) |
| Space Quest III | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| King's Quest IV | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| King's Quest I | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| Space Quest I enhanced (demo) | Tested at 12 MHz | Tested with 4 MB RAM | A hard disk or 32 MB image |

\* Sierra's usual minimum for its IIGS AGI games (Manhunter 2 runs on Manhunter: New York's interpreter); not
yet checked on a real 512K machine. The SCI games run on a stock 2.8 MHz IIGS too, but slowly. The SCI1 engine for Space Quest I (still in progress)
targets a 12 MHz IIGS with 4 MB.

## Running the disks

The disks are ProDOS hard-disk images (`.po`) that boot straight into the game.

1. In GSplus, open the configuration menu (F4) and set a ROM 03 file you own.
2. Mount the disk as slot 7, drive 1. In the config file, that line is `s7d1 = <path to the .po>`.
3. For Space Quest III and King's Quest IV, set the speed to 8 MHz, like an accelerated IIGS: in the config file
   both `g_limit_speed = 3` (the 8 MHz mode; without it GSplus runs unlimited) and `g_zip_speed_mhz = 8`, or
   choose 8 MHz in the configuration menu (F4).
   For Space Quest I enhanced, use 12 MHz (`g_zip_speed_mhz = 12`) and 4 MB of memory
   (`g_mem_size_exp = 3145728`, a 3 MB card plus the IIGS's own 1 MB).
4. Restart the emulated IIGS.

In Space Quest III and King's Quest IV, press Esc for the menu bar and type commands at the prompt; in Space
Quest III, Enter skips the opening. Saved games go in the game's folder unless you pick another.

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

This is a personal, non-commercial fan project. Space Quest III, King's Quest IV, King's Quest I and Manhunter 2 belong to their rights holders.
The disk images contain Sierra's game data and interpreter and Apple's system files, and the Space Quest III
disk also contains instrument samples made from Roland MT-32 ROMs.
