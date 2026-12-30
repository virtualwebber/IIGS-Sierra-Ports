# Apple IIGS ports of Sierra adventures

Personal fan projects that bring Sierra On-Line adventure games to the Apple IIGS. Sierra never released these
versions for the IIGS, though it did release older versions of King's Quest I, King's Quest IV and Space Quest I. They are tested in [Cortland](https://github.com/virtualwebber/Cortland-Emulator), my own Apple IIGS emulator for Windows, and on a real Apple IIGS with a ZipGS
accelerator and 4 MB of RAM.

**Roland MT-32 music on the IIGS.** Sierra composed much of this music for the Roland MT-32, an expensive add-on synthesizer that few players had.
These ports convert the MT-32 versions of the music and sound effects to play on the IIGS's own sound chip, so no MT-32 is needed. Each piece gets its
own set of instruments, sampled from an emulated MT-32 and fitted into the chip's 64K of sound memory, and is then compared with the original.
It is being done game by game and is still going on: the status of each game below says which music it has.

**Sound accuracy.** The IIGS's sound chip doesn't behave quite as Apple's manual says: quiet notes, for example, come out much quieter. So a real IIGS was
recorded and measured, and Cortland was changed to match it. That makes it possible to judge the converted Roland MT-32 music in the
emulator and expect much the same from a real machine.

How it was measured, and what was found: [How Cortland's sound was matched to a real Apple IIGS](https://github.com/virtualwebber/Cortland-Emulator/blob/main/SoundAccuracy.md).

**These are not finished games.** They should all be playable, but they are very much a work in progress, with frequent updates, and the music and sound effects are still being adjusted.
Expect bugs, and changes from one version to the next.

The games are listed from the most complete to the least.

| Game | Version | State | How it works | Where it is | Minimum spec | Disk |
| --- | --- | --- | --- | --- | --- | --- |
| Space Quest III (1989, SCI) | 0.50 | In progress | SCI-IIGS, a new SCI0 interpreter written from scratch in 65816 assembly | Plays from the opening to the ending (checked with a scripted playthrough in an emulator), with walking, typed commands, menus and saved games; MT-32 music and effects for the whole game; Sierra's picture transitions, faster animation and room changes, stereo with a stereo card, Sierra's own digital recordings for nine effects, and quitting back to the IIGS | 8 MHz, 1.25 MB RAM, hard disk | `SQ3-IIGS-v0.50.po` |
| Space Quest I: The Sarien Encounter, enhanced (1991, SCI1 VGA) | 0.3 | In progress | SCI1-IIGS, a new SCI1 (256-colour VGA) engine, a fork of SCI-IIGS, aimed at a 12 MHz IIGS with 4 MB | The whole intro, then Roger walking with the mouse, icon bar, inventory and saved games; music and sound effects in the whole game, much faster rooms, stereo and the characters' own colours throughout; the later rooms have not been played through | 12 MHz, 4 MB RAM (tested) | `SQ1Enh-IIGS-v0.3.po` |
| King's Quest V (1990, SCI1 VGA, floppy release) | 0.3 | In progress | The same SCI1-IIGS engine | The whole intro, through to Crispin's house, then Graham walking in the first scenes with the mouse, icon bar, inventory and saved games; MT-32 music and sound effects in the whole game, stereo with a stereo card, much faster scenes, characters in their own colours and talking faces in the message boxes; the rest of the game has not been played through | 12 MHz, 4 MB RAM (tested) | `KQ5-SCI-IIGS-v0.3.po` |
| King's Quest IV (1988, SCI) | 0.25 | In progress | The same SCI-IIGS engine as Space Quest III | Plays from the opening to the ending (checked with a scripted playthrough in an emulator), with the opening's music on MT-32 instruments and the rest from Sierra's own IIGS version; inventory items have descriptions, and skin and brown no longer clash; no longer stops when Lolotte's goons appear; faster animation when several characters move | 8 MHz, 1.25 MB RAM, hard disk | `KQ4-SCI-IIGS-v0.25.po` |
| Manhunter 2: San Francisco (1989, AGI) | 0.21 | In progress | The DOS game data runs on Sierra's own IIGS AGI interpreter from Manhunter: New York | Plays from the opening to the ending (checked with a scripted playthrough in an emulator); the last puzzle, where one place could not be selected, is fixed. The PC sound is converted to IIGS music, with some of New York's own IIGS sound effects, and the menus show the IIGS keys | Stock IIGS (2.8 MHz), 512K RAM*, hard disk | `ManHunter2-SF-IIGS-v0.21.po` |
| Police Quest 2: The Vengeance (1988, SCI) | 0.2 | In progress | The same SCI-IIGS engine as Space Quest III | Plays from the opening to the ending (checked with a scripted playthrough in an emulator), with walking, typed commands, menus and saved games; MT-32 music and effects; 0.1 could not be finished | 8 MHz, 1.25 MB RAM, hard disk | `PQ2-SCI-IIGS-v0.2.po` |
| Codename: Iceman (1989, SCI) | 0.2 | In progress | The same SCI-IIGS engine | Plays from the opening to the ending (checked with a scripted playthrough in an emulator), the submarine voyage included, with walking, typed commands, menus and saved games; MT-32 music and effects; 0.1 could not be finished | 8 MHz, 1.25 MB RAM, hard disk | `ICE-SCI-IIGS-v0.2.po` |
| King's Quest I (1990, SCI remake) | 0.2 | In progress | The same SCI-IIGS engine as Space Quest III | Boots to its title screen and starts the game; typed commands work again (0.1 understood none); the music is AdLib based for the moment | 8 MHz, 1.25 MB RAM, hard disk | `KQ1-SCI-IIGS-v0.2.po` |
| The Colonel's Bequest (1989, SCI) | 0.1 | In progress | The same SCI-IIGS engine | The title, the fingerprint check, then Laura Bow in her bedroom as Act 1 begins, with walking, typed commands, menus and saved games; MT-32 music and effects; the story has not been played through | 8 MHz, 1.25 MB RAM, hard disk | `LB1-SCI-IIGS-v0.1.po` |

Each game has its own folder: [SpaceQuest3](SpaceQuest3), [SpaceQuest1Enhanced](SpaceQuest1Enhanced), [KingsQuest5](KingsQuest5),
[KingsQuest4](KingsQuest4), [ManHunter2](ManHunter2), [KingsQuest1](KingsQuest1), [PoliceQuest2](PoliceQuest2), [CodenameIceman](CodenameIceman) and [ColonelsBequest](ColonelsBequest), with the disk image, the changelog (`CHANGELOG.md`) and pictures.

## Space Quest III: the SCI-IIGS engine

Sierra never made an SCI interpreter for the IIGS, so this one is new: more than 40,000 lines of 65816 assembly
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
- **MT-32 music:** Space Quest III's music and sound effects, all but its digital recordings, play as on the Roland MT-32, on
  instruments sampled from an MT-32 emulation for the IIGS's Ensoniq sound chip.
- **Digital sound:** nine sound effects play Sierra's own digital recordings, and the opening's digitized effect
  plays alongside the music.
- **AdLib music:** used only where a game has no MT-32 version of a sound, on the AdLib (OPL2) instruments converted to
  wavetables. Space Quest III and King's Quest IV no longer use it. King's Quest I still does for its music, as do a
  few sounds in Police Quest 2 and The Colonel's Bequest.

Each part was checked against a PC reference model of the original interpreter and against Sierra's DOS
interpreter, so the game behaves as it does on the PC.

| Title screen | Junk freighter |
| --- | --- |
| ![Space Quest III title drawn by SCI-IIGS](SpaceQuest3/images/sq3-title.png) | ![Space Quest III junk freighter drawn by SCI-IIGS](SpaceQuest3/images/sq3-freighter.png) |

| The scanner | Roger in the junk bay |
| --- | --- |
| ![Space Quest III intro: the scanner scene](SpaceQuest3/images/sq3-scanner.png) | ![Space Quest III intro: Roger's escape pod in the junk bay](SpaceQuest3/images/sq3-junkbay.png) |

**Status:** early playable version 0.50. The game plays from the opening to the ending, checked with a scripted playthrough in an emulator.
The MT-32 music and effects have been checked one by one against a real MT-32 (emulated), and quitting returns to the IIGS. Version 0.3 plays
Sierra's own digital recordings for nine sound effects and makes light grey a step darker; 0.31 speeds up
animation. Version 0.32 understands typed commands again (0.3 and 0.31 did not), runs in 1 MB with the full MT-32
music, fixes a freeze after about 18 minutes, and brings sound back in step with the DOS version: a sound that is
interrupted carries on afterwards. It also removes clicks and crackles heard on a real IIGS. Version 0.33 keeps the music at
full speed while notes fade, and makes the game's volume setting and the Control Panel's Sound volume one. Version 0.34 changes rooms
in about half the time and animates busy scenes faster, plays the music in stereo on a IIGS with a stereo card, and
no longer crackles in the music after Roger dies. Version 0.35 redoes the opening music from the MT-32 and corrects the stereo on a real
IIGS, where sounds on the left could cut off. Version 0.36 puts the escape pod's tune and Roger's wake-up music in the opening back at their right
pitch (wrong in 0.35), understands plurals in typed commands, and no longer leaves old pieces of picture on the screen. Version 0.40 redoes
more than thirty sounds from the MT-32, from the cockpit to the end of the game, removes small clicks between sounds, and stops the
music while the game is paused. Version 0.50 adds the MT-32 music's drums, which were missing, to thirteen pieces, redoes the sounds of Phleebhut
(the wind, the lightning, the snake and the pods), and makes chance different at every start, so Arnoid no longer behaves the same each
time. Any key closes the speech bubbles in and outside Fester's shop. It needs 1.25 MB of memory. The opening still runs a little slower than on the PC at 8 MHz.

## Space Quest I enhanced (VGA)

Space Quest I: The Sarien Encounter, Sierra's 1991 VGA remake, is an SCI1 game: 256 colours, icons and the mouse
instead of typing. Sierra never made an SCI1 interpreter for the IIGS either, so this needs a second new engine,
SCI1-IIGS, aimed at a 12 MHz IIGS with 4 MB. It runs the DOS game's own resource files; each room's 256 colours
are fitted to the IIGS's super hi-res (16 palettes of 16 colours) by a plan made on the PC.

The disk plays the whole intro, with SQ1's theme close to how the MT-32 plays it. Click during the intro
for Sierra's skip dialog. Then Roger walks the Arcada's first rooms: click to walk (with Sierra's own path-finding),
move the pointer to the top of the screen for the icon bar, and use the inventory, the control panel and saved
games (Apple's standard file dialogs). The whole game has its music and sound effects, played by the IIGS's own
sound chip, in stereo with a stereo card.

| The Sarien Encounter | Roger Wilco in |
| --- | --- |
| ![Space Quest I on the IIGS: The Sarien Encounter](SpaceQuest1Enhanced/images/sq1-demo-sarien.png) | ![Space Quest I on the IIGS: Roger Wilco in](SpaceQuest1Enhanced/images/sq1-demo-roger.png) |

![Space Quest I on the IIGS: the self-destruct countdown starts on the Arcada](SpaceQuest1Enhanced/images/sq1-room4-countdown.png)

**Status:** early version 0.3. New in this version: music and sound effects in the whole game, several at once; busy rooms and
the intro run much faster; stereo; the characters keep their own colours in every room; and the game stands still while the
Control Panel is open. It has not been played through.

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

**Status:** early version 0.3. The intro and the first two scenes play. New in this version: music and sound effects in the whole
game, several at once; stereo; and nearly every scene runs much faster. Known issues: the later scenes have not been played through; a character right at the top of the
screen has the wrong colours; colours that shimmer on the PC stay still in the later scenes; walking runs a little under the
PC's speed at 12 MHz.

## King's Quest IV

King's Quest IV: The Perils of Rosella runs on the same SCI-IIGS engine as Space Quest III, from the DOS game's
own resource files. The copy-protection question is skipped, and saving and restoring use Apple's standard file
dialogs, as in Space Quest III. The music is Sierra's own IIGS version of King's Quest IV (the AGI one), played
the way that version's interpreter and Apple's Note Synthesizer play it. The opening's music, and three sounds that
version doesn't have, play on instruments made from the Roland MT-32.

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

**Status:** early version 0.25. The game plays from the opening to the ending, checked with a scripted playthrough in an emulator.
The opening has its music on MT-32 instruments; the rest of the game has Sierra's IIGS music. Characters behind a text box or menu now stay drawn when it closes. Version 0.21 fixes a stop when
Lolotte's goons appear, found by a playtester; 0.22 keeps characters moving at speed when several are on screen.
Version 0.23 understands typed commands again (0.21 and 0.22 did not), fixes a freeze after about 18 minutes, runs in 1 MB
and removes clicks when music stops or changes. Version 0.24 plays Sierra's IIGS music in 1 MB too, and has no AdLib music any more.
Version 0.25 plays the opening's music on MT-32 instruments, in stereo with a stereo card, changes rooms in about half the time, keeps
steady time in busy music, stops the music while the game is paused, and makes random events differ each time you start. It needs 1.25 MB of memory.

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

## King's Quest I

King's Quest I: Quest for the Crown, the 1990 SCI remake (version 1.000.051), on the same SCI-IIGS engine as Space Quest III. The music
is AdLib based for the moment.

| Title screen | The opening: the castle of Daventry |
| --- | --- |
| ![King's Quest I title screen drawn by SCI-IIGS](KingsQuest1/images/kq1-title.png) | ![King's Quest I opening: the castle of Daventry](KingsQuest1/images/kq1-opening.png) |

The title screen is from the IIGS build. The castle is drawn by the project's PC reference interpreter
from King's Quest I's own data.

**Status:** early version 0.2. The game boots to its title screen (Introduction, Begin Game, Credits, Continue
Game), and Begin Game starts the game. Typed commands work again (0.1 understood none). It needs 1.25 MB for now. The music is AdLib based for the moment.

## Police Quest 2

Police Quest 2: The Vengeance (version 1.001.000) on the same SCI-IIGS engine as Space Quest III, from the DOS game's own resource files.
The music and effects are the Roland MT-32 version's, on instruments made for the IIGS; the few sounds with no MT-32
part use the AdLib version. Saving and restoring use Apple's standard file dialogs.

After the title the game asks for the name of the person in a photo, as on the PC. A wrong name shows Sierra's
message, and then the game goes on.

| Title screen | The Lytton police station |
| --- | --- |
| ![Police Quest 2 title screen on the IIGS](PoliceQuest2/images/pq2-title.png) | ![Police Quest 2 on the IIGS: Sonny Bonds outside the Lytton police station](PoliceQuest2/images/pq2-station.png) |

**Status:** version 0.2. The game plays from the opening to the ending, checked with a scripted playthrough in an
emulator; 0.1 could not be finished. It has not been played through on a real IIGS yet.

## Codename: Iceman

Codename: Iceman (version 1.023) on the same SCI-IIGS engine, from the DOS game's own resource files. The music and
effects are the Roland MT-32 version's, on instruments made for the IIGS. Saving and restoring use Apple's standard
file dialogs. As on the PC, the submarine's coded messages need the code words from the game's manual.

| Title screen | The beach in Tahiti |
| --- | --- |
| ![Codename: Iceman title screen on the IIGS](CodenameIceman/images/ice-title.png) | ![Codename: Iceman on the IIGS: Commander Westland on the beach in Tahiti](CodenameIceman/images/ice-beach.png) |

**Status:** version 0.2. The game plays from the opening to the ending, the submarine's voyage included, checked with a
scripted playthrough in an emulator; 0.1 could not be finished. It has not been played through on a real IIGS yet. A few
rooms run a little under the PC's speed at 8 MHz.

## The Colonel's Bequest

The Colonel's Bequest (version 1.000.046, SCI 0.000.631), the first Laura Bow mystery, on the same SCI-IIGS engine, from
the DOS game's own resource files. The music and effects are the Roland MT-32 version's, on instruments made for the
IIGS's Ensoniq sound chip; the few sounds with no MT-32 part use the AdLib version. The game's volume setting and the
Control Panel's Sound volume are one. Saving and restoring use Apple's standard file dialogs.

After the title the game asks whose fingerprint it shows, as on the PC. A wrong name shows Sierra's message, and then
the game goes on.

| Title screen | Laura's bedroom |
| --- | --- |
| ![The Colonel's Bequest title screen on the IIGS](ColonelsBequest/images/lb1-title.png) | ![The Colonel's Bequest on the IIGS: Laura Bow in her bedroom in Act 1](ColonelsBequest/images/lb1-bedroom.png) |

**Status:** early version 0.1. The start plays, and 60 rooms have been opened and checked; the story has not been played
through. A few rooms run a little under the PC's speed at 8 MHz.

## Minimum specs

What each disk is built for. Every disk here starts and plays its opening in Cortland, with a ROM 01 and with a ROM 03. Space Quest III
has also been played on a real IIGS (ROM 01, ZipGS accelerator, 4 MB RAM).

| Game | CPU | Memory | Storage |
| --- | --- | --- | --- |
| Space Quest III | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| Space Quest I enhanced | Tested at 12 MHz | Tested with 4 MB RAM | A hard disk or 32 MB image |
| King's Quest V | Tested at 12 MHz | Tested with 4 MB RAM | A hard disk or 32 MB image |
| King's Quest IV | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| Manhunter 2: San Francisco | A stock IIGS (2.8 MHz) | 512K RAM* | A hard disk or 32 MB image (CFFA, BlueSCSI, emulator) |
| King's Quest I | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| Police Quest 2 | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| Codename: Iceman | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |
| The Colonel's Bequest | An accelerated IIGS at 8 MHz | 1.25 MB RAM | A hard disk or 32 MB image |

\* Sierra's usual minimum for its IIGS AGI games (Manhunter 2 runs on Manhunter: New York's interpreter); not
yet checked on a real 512K machine. The SCI games run on a stock 2.8 MHz IIGS too, but slowly. The SCI1 engine for Space Quest I and King's Quest V (still in progress)
targets a 12 MHz IIGS with 4 MB.

## Running the disks

The disks are ProDOS hard-disk images (`.po`) that boot straight into the game.

In **[Cortland](https://github.com/virtualwebber/Cortland-Emulator)**:

1. File > Disk 1: choose the disk image. The IIGS restarts with it.
2. Accelerator > Ideal, and Speed > 8 MHz, for Space Quest III, King's Quest IV, King's Quest I, Police Quest 2, Codename: Iceman and The Colonel's Bequest; 12 MHz for Space Quest I
   enhanced and King's Quest V. Manhunter 2 needs no accelerator (None).
3. Machine > Memory: the 4 MB card, which it starts with, is enough for every game.

In **another IIGS emulator**, or on a real IIGS with a hard-disk card such as a CFFA:

1. Use the disk image as the first hard disk (in most emulators: slot 7, drive 1), with an IIGS ROM file you own.
2. Set the speed and memory from the table above.
3. Restart the IIGS.

In the games with typed commands, press Esc for the menu bar and type commands at the prompt; in Space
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
- **Emulator:** testing in [Cortland](https://github.com/virtualwebber/Cortland-Emulator), my own Apple IIGS emulator.
- **Real machine:** testing on an Apple IIGS (ROM 01) with a ZipGS accelerator and 4 MB of RAM.

## Legal

This is a personal, non-commercial fan project. Space Quest III, King's Quest IV, King's Quest I, Police Quest 2, Codename: Iceman, The Colonel's Bequest, Space Quest I, King's Quest V and
Manhunter 2 belong to their rights holders.
The disk images contain Sierra's game data and interpreter and Apple's system files, and the disks
with MT-32 music also contain instrument samples made from Roland MT-32 ROMs.
