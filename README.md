# Apple IIGS ports of Sierra adventures

Personal fan projects that bring Sierra On-Line adventure games to the Apple IIGS. Sierra never released
these games for the IIGS. They are tested in Cortland, my own Apple IIGS emulator for Windows (not released yet).

| Game | How it works | Where it is | Minimum spec | Disk |
| --- | --- | --- | --- | --- |
| Manhunter 2: San Francisco (1989, AGI) | The DOS game data runs on Sierra's own IIGS AGI interpreter from Manhunter: New York | Version 0.2: boots and plays its opening through to the first street scenes (0.1 could stop in the opening with "No memory"). The PC sound is converted to IIGS music, with some of New York's own IIGS sound effects, and the menus show the IIGS keys. Parked | Stock IIGS (2.8 MHz), 512K RAM*, hard disk | `ManHunter2-SF-IIGS-v0.2.po` |
| Space Quest III (1989, SCI) | SCI-IIGS, a new SCI0 interpreter written from scratch in 65816 assembly | Early playable version 0.32: the full opening, then the junk freighter, with walking, typed commands, menus and saved games; MT-32 music and effects for the whole game; Sierra's picture transitions, faster drawing and animation, Sierra's own digital recordings for nine effects, and quitting back to the IIGS | 8 MHz, 1 MB RAM, hard disk | `SQ3-IIGS-v0.32.po` |
| King's Quest IV (1988, SCI) | The same SCI-IIGS engine | Early version 0.22: boots, the title and the opening play through to Rosella on the beach, with the music from Sierra's own IIGS version; inventory items have descriptions, and skin and brown no longer clash; no longer stops when Lolotte's goons appear; faster animation when several characters move | 8 MHz, 1 MB RAM, hard disk | `KQ4-SCI-IIGS-v0.22.po` |
| King's Quest I (1990, SCI remake) | The same SCI-IIGS engine | First version 0.1: boots to its title screen and starts the game; the music is AdLib based for the moment | 8 MHz, 1 MB RAM, hard disk | `KQ1-SCI-IIGS-v0.1.po` |
| Leisure Suit Larry 2 (1988, SCI) | The same SCI-IIGS engine | Initial alpha release 0.1: the whole opening, then Los Angeles with walking, typed commands, menus and saved games; every area of the game opens, but it has not been played through; the music is AdLib based for the moment | 8 MHz, 1.25 MB RAM, hard disk | `LL2-SCI-IIGS-v0.1.po` |
| Space Quest I: The Sarien Encounter, enhanced (1991, SCI1 VGA) | SCI1-IIGS, a new SCI1 (256-colour VGA) engine, a fork of SCI-IIGS, aimed at a 12 MHz IIGS with 4 MB | A playable demo: the whole intro with its MT-32 theme, then Roger walking the Arcada's first rooms with the mouse, icon bar, inventory and saved games; room 4 has its music and effects | 12 MHz, 4 MB RAM (tested) | `SQ1Enh_IIGS_Demo.po` |
| King's Quest V (1990, SCI1 VGA, floppy release) | The same SCI1-IIGS engine | Alpha release 0.2: the whole intro with its MT-32 music, through to Crispin's house, then Graham walking in the first scenes with the mouse, icon bar, inventory and saved games (Restore Game crashed in 0.1); characters in their own colours and talking faces in the message boxes; the rest of the game has not been played through | 12 MHz, 4 MB RAM (tested) | `KQ5-SCI-IIGS-v0.2.po` |

Each game has its own folder: [ManHunter2](ManHunter2), [SpaceQuest3](SpaceQuest3), [KingsQuest4](KingsQuest4),
[KingsQuest1](KingsQuest1), [LeisureSuitLarry2](LeisureSuitLarry2), [SpaceQuest1Enhanced](SpaceQuest1Enhanced) and [KingsQuest5](KingsQuest5), with the disk image, the changelog (`CHANGELOG.md`) and pictures.

## Manhunter 2: San Francisco

Sierra released Manhunter: New York for the IIGS, but not the San Francisco sequel. Sierra's AGI interpreter
keeps the game data separate from the engine, so the San Francisco DOS data was repacked for the New York
interpreter: the files were renamed to its game ID, the ID was patched, and the PC's 3-voice sound was
converted to IIGS MIDI sequences played on New York's sampled instruments. Two effects (the most used one and
the flying orbs) use New York's own recorded IIGS samples. The menus and help show the IIGS keys, as in New
York (`<Shift> 5` to save).

![Manhunter 2: San Francisco title screen on the IIGS](ManHunter2/images/mh2-title.png)

| Opening | First street scene |
| --- | --- |
| ![Manhunter 2 opening on the IIGS](ManHunter2/images/mh2-opening.png) | ![Manhunter 2 street scene on the IIGS](ManHunter2/images/mh2-street.png) |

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
- **MT-32 music:** Space Quest III's music and most of its sound effects play their Roland MT-32 parts, on
  instruments sampled from an MT-32 emulation for the IIGS's Ensoniq sound chip.
- **Digital sound:** nine sound effects play Sierra's own digital recordings, and the opening's digitized effect
  plays alongside the music.
- **AdLib music:** sounds with no MT-32 version (two in Space Quest III) use the AdLib (OPL2) instruments,
  converted to wavetables.

Each part was checked against a PC reference model of the original interpreter and against Sierra's DOS
interpreter, so the game behaves as it does on the PC.

| Title screen | Junk freighter |
| --- | --- |
| ![Space Quest III title drawn by SCI-IIGS](SpaceQuest3/images/sq3-title.png) | ![Space Quest III junk freighter drawn by SCI-IIGS](SpaceQuest3/images/sq3-freighter.png) |

| The scanner | Roger in the junk bay |
| --- | --- |
| ![Space Quest III intro: the scanner scene](SpaceQuest3/images/sq3-scanner.png) | ![Space Quest III intro: Roger's escape pod in the junk bay](SpaceQuest3/images/sq3-junkbay.png) |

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
| ![King's Quest IV title drawn by SCI-IIGS](KingsQuest4/images/kq4-title.png) | ![King's Quest IV opening: the throne room](KingsQuest4/images/kq4-opening.png) |

| King Graham's bedside | Rosella on the beach |
| --- | --- |
| ![King's Quest IV opening: King Graham's bedside](KingsQuest4/images/kq4-bedside.png) | ![King's Quest IV: Rosella on the beach in Tamir](KingsQuest4/images/kq4-beach.png) |

**Status:** early version 0.22. The game boots and the opening plays through to Rosella on the beach, with Sierra's
IIGS music. Characters behind a text box or menu now stay drawn when it closes. Version 0.21 fixes a stop when
Lolotte's goons appear, found by a playtester; 0.22 keeps characters moving at speed when several are on screen.

## King's Quest I

King's Quest I: Quest for the Crown, the 1990 SCI remake (version 1.000.051), on the same SCI-IIGS engine. The music
is AdLib based for the moment.

| Title screen | The opening: the castle of Daventry |
| --- | --- |
| ![King's Quest I title screen drawn by SCI-IIGS](KingsQuest1/images/kq1-title.png) | ![King's Quest I opening: the castle of Daventry](KingsQuest1/images/kq1-opening.png) |

The title screen is from the IIGS build. The castle is drawn by the project's PC reference interpreter
from King's Quest I's own data.

**Status:** first version 0.1. The game boots to its title screen (Introduction, Begin Game, Credits, Continue
Game), and Begin Game starts the game. The music is AdLib based for the moment.

## Leisure Suit Larry 2

Leisure Suit Larry Goes Looking for Love (in Several Wrong Places), version 1.002.000, on the same SCI-IIGS engine. It
has an older version of Sierra's interpreter than King's Quest IV: the engine recognises that from the game's data and
follows the older behaviour. The music is AdLib based for the moment.

The game starts with Sierra's photo and a phone number to complete from the little black book in the manual. After a
wrong number Sierra's message has a "Click to continue" button, and the game goes on. Then the opening plays; press Return during it to start the game. Press Esc for the menu bar, and type commands
at any time.

| Title screen | Larry and Eve |
| --- | --- |
| ![Leisure Suit Larry 2 title screen on the IIGS](LeisureSuitLarry2/images/ll2-title.png) | ![Leisure Suit Larry 2 opening on the IIGS: Larry mows Eve's lawn](LeisureSuitLarry2/images/ll2-eve.png) |

| Nontoonyt Island | Where the game starts |
| --- | --- |
| ![Leisure Suit Larry 2 opening on the IIGS: Nontoonyt Island](LeisureSuitLarry2/images/ll2-island.png) | ![Leisure Suit Larry 2 on the IIGS: Larry walks past Eve's garage](LeisureSuitLarry2/images/ll2-start.png) |

**Status:** initial alpha release, 0.1. The opening plays, and every area of the game was visited and compared with a PC
reference model of the original interpreter. It has not been played from start to finish.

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
| ![Space Quest I on the IIGS: The Sarien Encounter](SpaceQuest1Enhanced/images/sq1-demo-sarien.png) | ![Space Quest I on the IIGS: Roger Wilco in](SpaceQuest1Enhanced/images/sq1-demo-roger.png) |

![Space Quest I on the IIGS: the self-destruct countdown starts on the Arcada](SpaceQuest1Enhanced/images/sq1-room4-countdown.png)

**Status:** playable demo. The intro and the first rooms play; music and sound beyond the intro and that room, and
more speed for the intro's busiest scenes, come next. It needs a 12 MHz IIGS with 4 MB.

## King's Quest V

King's Quest V: Absence Makes the Heart Go Yonder! is the second game on the SCI1-IIGS engine, from Sierra's floppy
release (version 0.000.062), so the dialogue is text, not speech. Its interpreter is an earlier SCI1 than Space Quest
I's: the differences were read from the game's own DOS program and built into the engine, King's Quest V's own
path-finding among them.

At the title, answer the question with No to watch the intro. A click while it plays skips to the first scene. There,
click to walk, and move the pointer to the top of the screen for the icon bar, the inventory, the control panel and
saved games (Apple's standard file dialogs).

| Title screen | Castle Daventry |
| --- | --- |
| ![King's Quest V title screen on the IIGS](KingsQuest5/images/kq5-title.png) | ![King's Quest V intro on the IIGS: Mordack in front of Castle Daventry](KingsQuest5/images/kq5-daventry.png) |

| Cedric the owl | Crispin's house |
| --- | --- |
| ![King's Quest V intro on the IIGS: Graham and Cedric the owl](KingsQuest5/images/kq5-cedric.png) | ![King's Quest V intro on the IIGS: Graham talks to Crispin in his house](KingsQuest5/images/kq5-crispin.png) |

**Status:** alpha release, 0.2. The intro and the first two scenes play, and saved games can be restored (0.1 crashed). Known
issues: the later scenes have not been played through (sixteen were only opened and looked at), and have no music yet; a character right at the top of the
screen has the wrong colours; colours that shimmer on the PC stay still in the later scenes; walking runs a little under the
PC's speed at 12 MHz.

## Minimum specs

What each disk is built for. Every disk here starts and plays its opening in Cortland, with a ROM 01 and with a ROM 03. Space Quest III
has also been played on a real IIGS (ROM 01 with a ZipGS accelerator).

| Game | CPU | Memory | Storage |
| --- | --- | --- | --- |
| Manhunter 2: San Francisco | A stock IIGS (2.8 MHz) | 512K RAM* | A hard disk or 32 MB image (CFFA, BlueSCSI, emulator) |
| Space Quest III | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| King's Quest IV | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| King's Quest I | An accelerated IIGS at 8 MHz | 1 MB RAM | A hard disk or 32 MB image |
| Leisure Suit Larry 2 | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| Space Quest I enhanced (demo) | Tested at 12 MHz | Tested with 4 MB RAM | A hard disk or 32 MB image |
| King's Quest V | Tested at 12 MHz | Tested with 4 MB RAM | A hard disk or 32 MB image |

\* Sierra's usual minimum for its IIGS AGI games (Manhunter 2 runs on Manhunter: New York's interpreter); not
yet checked on a real 512K machine. The SCI games run on a stock 2.8 MHz IIGS too, but slowly. The SCI1 engine for Space Quest I and King's Quest V (still in progress)
targets a 12 MHz IIGS with 4 MB.

## Running the disks

The disks are ProDOS hard-disk images (`.po`) that boot straight into the game.

In **Cortland**:

1. File > Disk 1: choose the disk image. The IIGS restarts with it.
2. Accelerator > Ideal, and Speed > 8 MHz, for Space Quest III, King's Quest IV, King's Quest I and Leisure Suit Larry 2; 12 MHz for Space Quest I
   enhanced and King's Quest V. Manhunter 2 needs no accelerator (None).
3. Machine > Memory: the 4 MB card, which it starts with, is enough for every game.

In **another IIGS emulator**, or on a real IIGS with a hard-disk card such as a CFFA:

1. Use the disk image as the first hard disk (in most emulators: slot 7, drive 1), with an IIGS ROM file you own.
2. Set the speed and memory from the table above.
3. Restart the IIGS.

In Space Quest III, King's Quest IV and Leisure Suit Larry 2, press Esc for the menu bar and type commands at the prompt; in Space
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
- **Emulator:** testing in Cortland, my own Apple IIGS emulator (not released yet).

## Legal

This is a personal, non-commercial fan project. Space Quest III, King's Quest IV, King's Quest I, Leisure Suit Larry 2, Space Quest I, King's Quest V and
Manhunter 2 belong to their rights holders.
The disk images contain Sierra's game data and interpreter and Apple's system files, and the Space Quest III
disk also contains instrument samples made from Roland MT-32 ROMs.
