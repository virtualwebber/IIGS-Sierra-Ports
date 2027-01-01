# King's Quest IV (IIGS) changelog

## 0.30 (1 January 2027)

### Engine changes (SCI-IIGS engine 1.01; every SCI0 game gets these)

- New screens appear sooner: their pictures are drawn beforehand and kept on the disk.
- Quit is now Option-Z, as in Sierra's own IIGS games (it was Ctrl-Q); the menu shows it.
- Shorter pauses when effects follow each other with the MT-32 music: the sound chip keeps several sounds at once, and the next one is loaded while the game waits.
- Shorter pauses when a long piece of MT-32 music starts: it is read from the disk beforehand, a little at a time.
- Changing the music in the Sound menu can no longer freeze a real IIGS.
- MT-32 music with smooth fades no longer clicks in fast passages when the machine falls behind (heard at about 10 MHz with a stereo card).

### This game only

- The ending can no longer stop before its last message on a slow machine.
- On a fast IIGS more of the music and sounds play in their MT-32 versions: 5 to 30, 40, 58, 61, 69, 200 and the ending's music; a slow one still plays Sierra's IIGS music.
- The disk image is 12 MB; it was 8 MB.

## 0.26

### Engine changes (SCI-IIGS engine 0.52; every SCI0 game gets these)

- On a slow machine (a IIGS without an accelerator) a game that has lighter music plays that from the start.
- The Sound menu has the two kinds of music, with a tick at the one in use; you can change it at any time, also in a saved game from an earlier version.
- MT-32 music takes about 30% less of the processor's time and sounds the same, so the game runs more smoothly on slower machines.
- After restoring a game, all the words that room knows are understood at once; before, some only after leaving the room and coming back.

### This game only

- The lighter music is Sierra's own IIGS music, now for the opening too; the MT-32 plays only the few sounds that version lacks.
- The disk image is 8 MB; it was 32 MB.

## 0.25

### Engine changes (SCI-IIGS engine 0.50; every SCI0 game gets these)

- Random events, such as who turns up and when, now differ each time you start the game, as in Sierra's original; before, every start gave the same ones in the same order.
- A new screen opens in one go: buttons that are pictures no longer show before the rest of it.
- MT-32 music with many notes keeps steady time; it could fall behind and slow the game with it.
- Characters meant to move slowly do: some moved up to several times too fast.
- No white box where the pointer should be for a moment after saving or restoring.
- No more small clicks when one sound cuts another off, or when music starts again after a sound.
- Pausing the game stops the music and sounds, and they go on from the same place.
- Sounds that play a set number of times tell the game when they have finished, so a scene waiting for one goes on.
- Blocks of an old picture no longer stay on the screen when a scene draws its picture afresh.
- A typed line ending in a plural or a word with an ending ("look at guys") is understood; leftovers of an earlier line were read after it.
- After a long time going between busy rooms, message boxes and moving characters no longer stay behind on the picture.
- MT-32 music and sounds are in stereo on a IIGS with a stereo card, placed left and right as on the MT-32; Sierra's IIGS music already was.
- The game and its music stand still while the Control Panel is open, and go on together from the same place.
- Busy scenes animate faster, and rooms change in about half the time; with enough memory a room you go back to appears almost at once.

### This game only

- The title music (sound 1), the introduction's music (sound 2), King Graham's hat (sound 103), Genesta and Rosella (sound 105) and the music both scenes share (sound 104) play on MT-32 instruments, 1 and 103 with their drums; the other music is still Sierra's IIGS music.
- In the GS/OS Finder the game's folder has its own picture.
- King's Quest IV now needs 1.25 MB of memory; 0.24 ran in 1 MB.

## 0.24

- No AdLib music any more: Sierra's IIGS music, and MT-32 instruments for the three sounds it doesn't have (77, 79, 301).
- Sierra's IIGS music plays on a 1 MB IIGS too (it needed 1.5 MB).

## 0.23

- The game's volume setting and the Control Panel's are one: change either and both follow.
- Changing the volume in the Control Panel during the game works at once; 0 is silent.
- Music interrupted by a more important sound carries on after it, as in the DOS version.
- Music that stops, pauses or changes with the scene fades out in a hundredth of a second instead of being cut dead, which clicked on a real IIGS.
- A IIGS with less than 1 MB, or with too little memory free (a RAM disk), gets a message saying so and quits, instead of stopping with a red bar.
- Runs on a 1 MB IIGS: there the music is the AdLib version; Sierra's IIGS music needs 1.5 MB.
- Sound effects a room loads ahead start on time, without the short wait for the disk.
- The start picker (hold Alt as the game starts) lists the opening's scenes and "start playing"; for later places use Sierra's debug teleport.
- Typed commands are understood again (in 0.21 and 0.22 no typed line was understood).
- Fixed a freeze that could come about every 18 minutes of play (a looping sound's timer).

## 0.22

- Faster: characters keep their walking speed better when other animation is on screen (shared engine speed-up).

## 0.21

- No longer stops when Lolotte's goons appear (a missing engine call, CoordPri, found by a playtester).

## 0.2

- New: looking at an inventory item now shows a description under its name and picture, taken from Sierra's IIGS (AGI) King's Quest IV (Sierra's SCI version shows none).
- Skin is a little lighter (`$F55` to `$F76`) and brown a little darker (`$A50` to `$940`), so they no longer look alike and clash; the other 14 colours are unchanged.
- Characters behind a text box (or a menu) no longer vanish when it closes: they are drawn again, as Sierra's interpreter does.

## 0.1

- Music is now Sierra's own IIGS (AGI) version of King's Quest IV, played as its interpreter and Apple's Note Synthesizer play it (3 sounds with no IIGS match stay AdLib).
- Saved games are named KQ4.SAVE and have their own file type, so they don't mix with Space Quest III's.
- Save and Restore use Apple's Standard File dialogs, as in Space Quest III (the engine now does this for any SCI game).
- Copy-protection question skipped (script 701 goes straight on, as after a right answer).
- Engine updates from Space Quest III 0.2: faster drawing and scripts, dialog icons, quitting returns to the IIGS.
- First build: boots, copy protection (full question), title and the opening play; AdLib music for now.
- Project started: KQ4 1.006.004 (SCI) on the SCI-IIGS engine, with the music of Sierra's IIGS version.
