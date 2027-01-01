# Sierra adventures on the Apple IIGS

Ten Sierra On-Line adventure games, playing on the Apple IIGS from their original DOS game data. Sierra never released these versions for the IIGS.

This is a personal, non-commercial fan project. Nine of the games run on new game engines, written from scratch in 65816 assembly. The tenth,
Manhunter 2, runs on Sierra's own IIGS interpreter.

| | | |
| :---: | :---: | :---: |
| ![Space Quest III title screen on the IIGS](SpaceQuest3/images/sq3-title.png)<br>**Space Quest III** | ![King's Quest IV title screen on the IIGS](KingsQuest4/images/kq4-title.png)<br>**King's Quest IV** | ![King's Quest V title screen on the IIGS](KingsQuest5/images/kq5-title.png)<br>**King's Quest V** |
| ![Hero's Quest title screen on the IIGS](HerosQuest/images/hq1-title.png)<br>**Hero's Quest** | ![Police Quest 2 title screen on the IIGS](PoliceQuest2/images/pq2-title.png)<br>**Police Quest 2** | ![Codename: Iceman title screen on the IIGS](CodenameIceman/images/ice-title.png)<br>**Codename: Iceman** |
| ![The Colonel's Bequest title screen on the IIGS](ColonelsBequest/images/lb1-title.png)<br>**The Colonel's Bequest** | ![King's Quest I title screen on the IIGS](KingsQuest1/images/kq1-title.png)<br>**King's Quest I** | ![Space Quest I title screen on the IIGS](SpaceQuest1Enhanced/images/sq1-demo-sarien.png)<br>**Space Quest I** |
| ![Manhunter 2 title screen on the IIGS](ManHunter2/images/mh2-title.png)<br>**Manhunter 2** |  |  |

**Space Quest III is finished.** The other games are works in progress, and their music and sound effects are still being adjusted.
Found a problem with a completed release? [Please report it](#reporting-a-problem).

**Roland MT-32 music on the IIGS.** Sierra composed much of this music for the Roland MT-32, an expensive add-on synthesizer that few players had.
These ports convert the MT-32 versions of the music and sound effects to play on the IIGS's own sound chip, so no MT-32 is needed. Each piece gets its
own set of instruments, sampled from an emulated MT-32 and fitted into the chip's 64K of sound memory, and is then compared with the original.
It is being done game by game and is still going on: the status of each game below says which music it has.

**Sound accuracy.** The IIGS's sound chip doesn't behave quite as Apple's manual says: quiet notes, for example, come out much quieter. So a real IIGS was
recorded and measured, and Cortland was changed to match it. That makes it possible to judge the converted Roland MT-32 music in the
emulator and expect much the same from a real machine.

How it was measured, and what was found: [How Cortland's sound was matched to a real Apple IIGS](https://github.com/virtualwebber/Cortland-Emulator/blob/main/SoundAccuracy.md).

[Completed games](#completed-games) · [In-progress games](#in-progress-games) · [What you need](#what-you-need) · [Running a disk](#running-a-disk) · [Without an accelerator](#without-an-accelerator) · [How it was done](#how-it-was-done) · [About each game](#about-each-game) ·
[Reporting a problem](#reporting-a-problem) · [Credits](#credits) · [Legal](#legal)

## Completed games

| Game | Version | How far it plays | Music |
| --- | --- | --- | --- |
| [Space Quest III](#space-quest-iii) (1989) | [1.01](SpaceQuest3/CHANGELOG.md) | Start to finish | MT-32; AdLib on slow machines |

## In-progress games

| Game | Version | How far it plays | Music |
| --- | --- | --- | --- |
| [King's Quest IV](#kings-quest-iv) (1988) | [0.30](KingsQuest4/CHANGELOG.md) | Start to finish | Sierra's IIGS music, and more and more of it MT-32; Sierra's on slow machines |
| [Manhunter 2: San Francisco](#manhunter-2-san-francisco) (1989) | [0.21](ManHunter2/CHANGELOG.md) | Start to finish | PC music converted for the IIGS, with some of Manhunter: New York's own IIGS sounds |
| [Police Quest 2](#police-quest-2) (1988) | [0.3](PoliceQuest2/CHANGELOG.md) | Start to finish | MT-32; AdLib on slow machines |
| [Codename: Iceman](#codename-iceman) (1989) | [0.3](CodenameIceman/CHANGELOG.md) | Start to finish | MT-32; AdLib on slow machines |
| [Space Quest I, VGA remake](#space-quest-i-vga-remake) (1991) | [0.4](SpaceQuest1Enhanced/CHANGELOG.md) | Start to finish | MT-32 |
| [King's Quest V](#kings-quest-v) (1990) | [0.4](KingsQuest5/CHANGELOG.md) | Start to finish | MT-32 |
| [The Colonel's Bequest](#the-colonels-bequest) (1989) | [0.3](ColonelsBequest/CHANGELOG.md) | Start to finish | MT-32; AdLib on slow machines |
| [Hero's Quest](#heros-quest) (1989) | [0.1](HerosQuest/CHANGELOG.md) | Start to finish | MT-32; AdLib on slow machines |
| [King's Quest I, SCI remake](#kings-quest-i-sci-remake) (1990) | [0.2](KingsQuest1/CHANGELOG.md) | Part of the way; it can freeze | AdLib, for now |

- The version links to the game's changelog. The disk images are in the game folders: [Space Quest III](SpaceQuest3), [King's Quest IV](KingsQuest4),
  [Manhunter 2](ManHunter2), [Police Quest 2](PoliceQuest2), [Codename: Iceman](CodenameIceman), [Space Quest I](SpaceQuest1Enhanced),
  [King's Quest V](KingsQuest5), [The Colonel's Bequest](ColonelsBequest), [Hero's Quest](HerosQuest) and [King's Quest I](KingsQuest1).
- **Start to finish** means that a script played the whole game, from the opening to the ending, in an emulator.
- **MT-32** means the music written for the Roland MT-32, converted to the IIGS's own sound chip. You don't need an MT-32.
- With a stereo card, the MT-32 music plays in stereo.

## What you need

| Game | Minimum | Recommended |
| --- | --- | --- |
| Space Quest III, King's Quest I, King's Quest IV, Police Quest 2, Codename: Iceman, The Colonel's Bequest, Hero's Quest | 2.8 MHz (a standard IIGS; slow), 1.25 MB of memory | 8 MHz or faster, 1.5 MB of memory |
| Space Quest I, King's Quest V | 12 MHz, 4 MB of memory | The same |
| Manhunter 2 | 2.8 MHz, 512K of memory* | The same |

- **Hard disk:** every game needs one, or a card or emulator that stands in for one. The disk images are 32 MB, except The Colonel's Bequest, Hero's Quest and King's Quest I (16 MB), and Space Quest III, King's Quest IV, Police Quest 2 and Codename: Iceman (12 MB). Each one has room for saved games.
- **Speed:** a standard IIGS runs at 2.8 MHz. To reach 8 or 12 MHz it needs an accelerator card, such as a ZipGS or TransWarp GS. Most of the games also start without one, but run slowly: see [Without an accelerator](#without-an-accelerator).
- **Memory:** the 8 MHz games don't need more than this. If there is more, they use it to keep rooms you have visited ready, so going back to them is faster.
- **Sound:** a stereo card is optional.
- Space Quest I and King's Quest V have only been tested at 12 MHz with 4 MB, so less may work, but slower.

\* Sierra's usual minimum for its games of this kind. Not yet checked on a real 512K machine.

## Running a disk

Each disk is a ProDOS hard-disk image (`.po`) that starts straight into its game.

**In [Cortland](https://github.com/virtualwebber/Cortland-Emulator)**, my own IIGS emulator for Windows:

1. File > Disk 1: choose the disk image. The IIGS restarts with it.
2. Accelerator > Ideal, then Speed: 8 or 12 MHz, as in [What you need](#what-you-need). Manhunter 2 needs no accelerator.
3. Leave the memory at 4 MB, which is enough for every game.

**In another emulator, or on a real IIGS** with a hard-disk card such as a CFFA:

1. Use the disk image as the first hard disk (in most emulators: slot 7, drive 1). An emulator also needs an IIGS ROM file that you own.
2. Set the speed and memory from [What you need](#what-you-need), and restart the IIGS.

**Playing:** in the games with typed commands, just type; Esc opens the menu bar. In Space Quest I and King's Quest V, click to walk, and move the
pointer to the top of the screen for the icons. In every game but Manhunter 2, saving and restoring use Apple's standard file boxes, so any folder or disk will do.

## Without an accelerator

A standard IIGS runs at 2.8 MHz. Manhunter 2 is made for that. The other games are made for a faster machine, and none of them has been played from start to finish at 2.8 MHz yet. This is what to expect without one:

| Games | At 2.8 MHz |
| --- | --- |
| Manhunter 2 | Runs as intended |
| The 8 MHz games | Run, but rooms take longer to appear, characters move more slowly, and typed commands take longer to answer. [Some animation is left out](#slower-machines-show-less-animation) |
| Space Quest I and King's Quest V | Not recommended: they need about 12 MHz |

### Slower machines get lighter music: AdLib or Sierra's own IIGS music

The converted MT-32 music sounds best, but playing it takes a large share of a 2.8 MHz processor's time, and that slows the game down. So on a slow machine
the SCI-IIGS games play a lighter version of their music instead:

| Game | Fast machine (about 8 MHz) | Slow machine (2.8 MHz) |
| --- | --- | --- |
| Space Quest III, King's Quest I, Police Quest 2, Codename: Iceman, The Colonel's Bequest, Hero's Quest | MT-32 | **AdLib**: Sierra's music for the PC's AdLib sound card, played on the IIGS's own sound chip |
| King's Quest IV | MT-32 in the opening, the ending and about a third of the other sounds so far; Sierra's IIGS music for the rest | **Sierra's IIGS music** throughout; MT-32 only for the few sounds it lacks |

- **It is automatic.** The game measures the machine's speed as it starts, and picks the music.
- **You can change it.** The Sound menu shows which music is playing, and lets you switch.

<p align="center">
  <img src="SpaceQuest3/images/sq3-sound-menu.png" width="640" alt="Space Quest III's Sound menu, with a tick at MT-32 Music and AdLib Music below it">
</p>

In King's Quest IV, the second choice is Apple IIGS Music.

Space Quest I and King's Quest V play their MT-32 music at every speed.

The SCI-IIGS games also play the MT-32 music with about 30% less work than before for the processor, which helps at every speed. In an emulator at 2.8 MHz, Space
Quest III's opening, from the Sierra logo to the junk bay, took 5 minutes with version 0.50 and just under 4 with 0.51, the first with this change.

### Slower machines show less animation

This is Sierra's own design. Before a game starts, it counts for one second how fast the computer is. On a slow one it leaves out some of
the extra animation. For example:

- **Space Quest III:** the customers in Monolith Burger and the shredder in the junk bay are still pictures.
- **King's Quest IV:** the waves on the beaches stand still, and the seagulls are left out.

## How it was done

**The idea.** A Sierra adventure comes in two parts: the game itself, stored as data (scripts, pictures, characters, sounds and text), and a program called
the interpreter, which plays that data. With an interpreter for the IIGS, the DOS game's data can be played there. That is what this project adds.

**New engines.** Sierra made no IIGS interpreter for its SCI games, so these are new, written with the help of Claude, Anthropic's AI:

| Engine | Plays | Games here |
| --- | --- | --- |
| SCI-IIGS | Sierra's 16-colour SCI games | Space Quest III, King's Quest I and IV, Police Quest 2, Codename: Iceman, The Colonel's Bequest, Hero's Quest |
| SCI1-IIGS, which grew out of it | The later 256-colour games | Space Quest I, King's Quest V |

- **All assembly.** SCI-IIGS is more than 40,000 lines of 65816 assembly: the scripts, drawing, typed commands, menus, music and saved games.
- **Pictures are drawn beforehand.** A Sierra picture is a list of lines, fills and brush strokes. A PC draws each one once, and the IIGS only unpacks it, so rooms open sooner.
- **One engine, many games.** Sierra kept changing its interpreter. The engine tells the versions apart from the game's data and behaves accordingly.
- **The slow work is done beforehand.** A PC prepares what would be too much for a IIGS, mainly the instruments for the music. For the 256-colour games
  it also works out how each room's colours fit the IIGS, which shows 16 sets of 16 colours.

**The music.** Sierra wrote much of this music for the Roland MT-32, an expensive add-on that few players had. For each piece, small instruments are
sampled from an emulated MT-32 and fitted into the 64K of memory of the IIGS's sound chip. The IIGS then plays the game's own notes on them, live. It isn't
a recording, so the music still follows what happens in the game.

**Checking it.**

- **Against Sierra's own program.** Where it wasn't clear what a game should do, Sierra's DOS interpreter was the reference.
- **Against a second version.** Another interpreter, written in Python for the PC, runs the same games, so the two can be compared step by step.
- **By playing.** Scripts play whole games from start to finish in Cortland.
- **On a real machine.** Space Quest III has been played on a real IIGS. The IIGS's sound chip doesn't behave quite as Apple's manual says, so a real one was
  recorded and measured, and Cortland was matched to it: [how that was done](https://github.com/virtualwebber/Cortland-Emulator/blob/main/SoundAccuracy.md).

## About each game

What changed in each version is in the `CHANGELOG.md` in the game's folder.

### Space Quest III

**The story:** Roger Wilco, space janitor and accidental hero, is drifting in his escape pod when a robot garbage freighter scoops him up with the rest of the junk.
Once he finds a way out, he learns that the Two Guys from Andromeda, his favourite game designers, are being held by the software pirates of ScumSoft, and sets off to rescue them.

The first game on SCI-IIGS, and the first to be finished. It has Sierra's picture transitions, the MT-32 music and effects for the whole game, and nine of
Sierra's own digital recordings; with the AdLib music, more of them play.

One thing goes beyond the PC version: in the final space battle the mouse moves the cross-hairs and its button fires. The keys still work as well.

| World O' Wonders on Phleebhut | Roger in the junk bay |
| --- | --- |
| ![Space Quest III: Roger outside World O' Wonders on the planet Phleebhut](SpaceQuest3/images/sq3-phleebhut.png) | ![Space Quest III: the escape pod in the junk bay](SpaceQuest3/images/sq3-junkbay.png) |

### King's Quest IV

**The story:** King Graham falls gravely ill, and only a magic fruit from the distant land of Tamir can save him. His daughter, Princess Rosella, goes to find it.
She has one day to do so, and to recover the good fairy Genesta's stolen talisman from the wicked Lolotte, or she can never go home.

The Perils of Rosella, in its SCI version. Sierra did release an older AGI version of this game for the IIGS, with music of its own. On a slow machine you hear that
music, played the way that version plays it. On a fast one the opening, the ending and a growing part of the rest use the MT-32 versions instead.

Two things go beyond Sierra's SCI version: inventory items have descriptions, taken from Sierra's IIGS release, and skin and brown are slightly different
shades so that they no longer clash. The copy-protection question is skipped.

| The throne room | Rosella on the beach |
| --- | --- |
| ![King's Quest IV: the throne room](KingsQuest4/images/kq4-opening.png) | ![King's Quest IV: Rosella on the beach in Tamir](KingsQuest4/images/kq4-beach.png) |

### Manhunter 2: San Francisco

**The story:** It is 2004, and the Orbs, giant floating eyeballs from space, rule what is left of humanity. You have chased the murderer Phil Cook from New York and
crash in San Francisco, where you take a dead manhunter's place. While you investigate for the Orbs, you work against them.

Sierra released Manhunter: New York for the IIGS, but not this sequel. It is an older kind of Sierra game (AGI), so it needs no new engine: the DOS data was repacked to
run on New York's IIGS interpreter. The PC's sound was converted to IIGS music, with a few of New York's own recorded effects, and the menus show the IIGS keys.

| Opening | First street scene |
| --- | --- |
| ![Manhunter 2: the opening on the IIGS](ManHunter2/images/mh2-opening.png) | ![Manhunter 2: a street scene on the IIGS](ManHunter2/images/mh2-street.png) |

### Police Quest 2

**The story:** Sonny Bonds, now a homicide detective in Lytton, put the drug dealer Jessie Bains, the "Death Angel", behind bars. Bains escapes and goes after
the people who sent him there, Sonny and his girlfriend Marie among them. Catching him takes careful evidence work and proper police procedure.

The Vengeance, on SCI-IIGS. After the title it asks for the name of the person in a photo, as on the PC. A wrong name shows Sierra's message, and then
the game goes on. A few sounds with no MT-32 version use the AdLib one. Not yet played through on a real IIGS.

| Title screen | The Lytton police station |
| --- | --- |
| ![Police Quest 2 title screen on the IIGS](PoliceQuest2/images/pq2-title.png) | ![Police Quest 2: outside the Lytton police station](PoliceQuest2/images/pq2-station.png) |

### Codename: Iceman

**The story:** Commander John Westland of the US Navy is on leave in Tahiti when he is called back to duty. An American ambassador has been kidnapped, and world peace
is at risk. Westland must cross the ocean in a nuclear submarine, past enemy ships, and bring the ambassador home.

On SCI-IIGS, and playable to the end, the submarine voyage included. As on the PC, the submarine's coded messages need the code words from the game's
manual. A few rooms run a little under the PC's speed at 8 MHz. Not yet played through on a real IIGS.

| Title screen | The beach in Tahiti |
| --- | --- |
| ![Codename: Iceman title screen on the IIGS](CodenameIceman/images/ice-title.png) | ![Codename: Iceman: the beach in Tahiti](CodenameIceman/images/ice-beach.png) |

### Space Quest I, VGA remake

**The story:** Roger Wilco, a janitor on the spaceship Arcada, wakes from a nap in the broom closet to find the ship overrun by the Sariens. They have stolen the
Star Generator, a device powerful enough to destroy worlds. The last of the crew, Roger has to escape before the ship blows up, and then get it back.

The Sarien Encounter, Sierra's 1991 remake with 256 colours, icons and the mouse, and the first game on SCI1-IIGS. Click during the intro to skip it.
The whole game has its music and effects, and it plays to the end. Not yet played through on a real IIGS.

| The Sarien Encounter | Roger Wilco |
| --- | --- |
| ![Space Quest I on the IIGS: The Sarien Encounter](SpaceQuest1Enhanced/images/sq1-demo-sarien.png) | ![Space Quest I on the IIGS: Roger Wilco](SpaceQuest1Enhanced/images/sq1-demo-roger.png) |

### King's Quest V

**The story:** King Graham comes home from a walk to find that his castle has vanished, with his family inside. The evil wizard Mordack has taken it. With Cedric,
a talking owl, for company, Graham travels through Serenia, across desert, mountains and sea, to face Mordack and rescue them.

Absence Makes the Heart Go Yonder!, from the floppy release, so the characters talk in text, not speech. At the title, answer No to watch the intro; a
click skips it.

Known issues: a character right at the top of the screen has the wrong colours, colours that shimmer on the PC stay still in the later scenes, and walking is
a little slower than on the PC at 12 MHz. It plays to the end, but has not been played through on a real IIGS.

| Cedric the owl | Crispin's house |
| --- | --- |
| ![King's Quest V: Graham and Cedric the owl](KingsQuest5/images/kq5-cedric.png) | ![King's Quest V: Graham in Crispin's house](KingsQuest5/images/kq5-crispin.png) |

### The Colonel's Bequest

**The story:** It is 1925, and Laura Bow, a journalism student, spends a weekend with her friend Lillian at the lonely Louisiana estate of Colonel Dijon. The old
colonel has gathered his quarrelsome relatives to tell them about his will. One by one they start to die, and Laura has the night to find out why.

The first Laura Bow mystery, on SCI-IIGS. After the title it asks whose fingerprint it shows, as on the PC. A wrong name shows Sierra's message, and then the
game goes on. All eight acts play, to the ending. A few rooms run a little under the PC's speed at 8 MHz. Not yet played through on a real IIGS.

| Title screen | Laura's bedroom |
| --- | --- |
| ![The Colonel's Bequest title screen on the IIGS](ColonelsBequest/images/lb1-title.png) | ![The Colonel's Bequest: Laura Bow in her bedroom](ColonelsBequest/images/lb1-bedroom.png) |

### Hero's Quest

**The story:** The valley of Spielburg needs a hero. Brigands rob its roads, the Baron's son and daughter have disappeared, and the witch Baba Yaga has laid a curse on
him. You answer the advertisement as a fighter, a magic user or a thief, and each has their own way through the game.

So You Want To Be A Hero, the first game of the series later called Quest for Glory, on SCI-IIGS. Part adventure, part role-playing game: your skills grow as you use
them, and some monsters have to be fought. At the end you can save your hero to a file, as on the PC. Not yet played through on a real IIGS.

| The town of Spielburg | The healer's house |
| --- | --- |
| ![Hero's Quest: the shops in the town of Spielburg](HerosQuest/images/hq1-street.png) | ![Hero's Quest: the healer's house in the forest](HerosQuest/images/hq1-healer.png) |

| The Frost Giant | A fight with a brigand |
| --- | --- |
| ![Hero's Quest: the Frost Giant in the snow](HerosQuest/images/hq1-giant.png) | ![Hero's Quest: a fight with a brigand](HerosQuest/images/hq1-fight.png) |

### King's Quest I, SCI remake

**The story:** The kingdom of Daventry has fallen on hard times since its three magic treasures were lost: a mirror, a shield and a chest of gold. The dying King
Edward sends his bravest knight, Sir Graham, to bring them back. If he succeeds, he will be the next king.

Quest for the Crown, Sierra's 1990 remake, on SCI-IIGS. It can't be finished yet: this version can freeze partway. Its music is the AdLib version for now.

![King's Quest I title screen on the IIGS](KingsQuest1/images/kq1-title.png)

## Reporting a problem

**Please only raise issues for version 1.0 or later of a game.** Earlier versions are still being worked on.

Please [open an issue on GitHub](https://github.com/virtualwebber/IIGS-Sierra-Ports/issues/new) in this repository. You need a free GitHub account. Have a look at the
[issues already there](https://github.com/virtualwebber/IIGS-Sierra-Ports/issues) first: if yours is listed, add what you know to it.

It helps to say:

- **The game and its version**, for example Space Quest III 1.01.
- **Where you were**, what you did or typed just before, and what happened. If you can make it happen again, say how.
- **Your machine:** a real IIGS (ROM version, memory, accelerator and its speed, hard-disk card) or an emulator (which one, and its speed and memory settings).
- **A picture of the screen**, if something looks wrong or an error is shown.
- **For a sound that is wrong:** which music was playing, and whether you were using the built-in speaker, headphones or a stereo card.

A saved game from just before the problem is a great help. Please don't attach Sierra's game files, disk images of the games, or ROM files.

## Credits

- **The games:** Sierra On-Line, and the people who made them. Space Quest III's music is by Bob Siebenberg, and the "Space Quest Theme" by Scott Murphy and
  Mark Crowe.
- **MT-32 instruments:** sampled from [Munt](https://github.com/munt/munt), the MT-32 emulator.
- **MT-32 reference:** Quest Studios' [complete MIDI soundtracks](https://www.midimusicadventures.com/queststudios/midi-soundtracks/complete-soundtracks/).
  Tom Lewandowski recorded their Space Quest III directly from the game; its MT-32 start-up is used here. Their
  [Roland MT-32 Resource Center](https://www.midimusicadventures.com/queststudios/mt32-resource/) was a help too.
- **Testing:** in [Cortland](https://github.com/virtualwebber/Cortland-Emulator), with a ROM 01 and a ROM 03, and on a real Apple IIGS (ROM 01, ZipGS accelerator, 4 MB).

## Legal

This is a personal, non-commercial fan project, with no connection to Sierra or Apple. The games belong to their rights holders. The disk images contain Sierra's game data,
in Manhunter 2's case also its interpreter, and Apple's system files. The disks with MT-32 music also contain instrument samples made from Roland MT-32 ROMs.
