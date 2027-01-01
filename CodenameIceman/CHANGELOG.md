# Codename: Iceman (IIGS) changelog

## 0.3 (1 January 2027)

### Engine changes (SCI-IIGS engine 1.01; every SCI0 game gets these)

- New screens appear sooner: their pictures are drawn beforehand and kept on the disk.
- Quit is now Option-Z, as in Sierra's own IIGS games (it was Ctrl-Q); the menu shows it.
- Shorter pauses when effects follow each other with the MT-32 music: the sound chip keeps several sounds at once, and the next one is loaded while the game waits.
- Shorter pauses when a long piece of MT-32 music starts: it is read from the disk beforehand, a little at a time.
- The Sound menu has a choice of two kinds of music, MT-32 and AdLib, with a tick at the one in use; it changes while the game plays.
- A slow IIGS (one without an accelerator) starts with the AdLib music, which leaves the game more of the machine's time.
- MT-32 music with smooth fades no longer clicks in fast passages when the machine falls behind (heard at about 10 MHz with a stereo card).
- MT-32 music takes about 30% less of the processor's time and sounds the same, so the game runs more smoothly on slower machines.

### This game only

- The game has AdLib music, made to sound as the DOS version does on an AdLib card.
- The disk image is 12 MB; it was 32 MB.

## 0.2

### Engine changes (SCI-IIGS engine 0.51; every SCI0 game gets these)

- After restoring a game, all the words that room knows are understood at once; before, some only after leaving the room and coming back.
- Saving and restoring keep working in a long game; from the submarine on, their boxes could stop opening.
- One cause of the game stopping when a question is answered with nothing over and over is gone; it now takes over 100 empty answers in a row, where about 56 were enough.
- Random events now differ each time you start the game, as in Sierra's original.
- MT-32 music with many notes keeps steady time; it could fall behind and slow the game with it.
- Characters meant to move slowly do: some moved up to several times too fast.
- No white box where the pointer should be for a moment after saving or restoring.
- No more small clicks when one sound cuts another off, or when music starts again after a sound.
- Pausing the game stops the music and sounds, and they go on from the same place.
- Sounds that play a set number of times tell the game when they have finished, so a scene waiting for one goes on.
- Blocks of an old picture no longer stay on the screen when a scene draws its picture afresh.
- A typed line ending in a plural or a word with an ending ("look at guys") is understood; leftovers of an earlier line were read after it.
- After a long time going between busy rooms, message boxes and moving characters no longer stay behind on the picture.
- Stereo on a real IIGS: notes heard on both sides are as loud as they should be; they were too quiet, and soft ones nearly lost a side.
- Stereo: sounds that are a single recording are placed left and right as on the MT-32; before, they stayed in the middle.
- Stereo: music and sounds stay spread over both sides; one side could go quiet in busy moments.
- The game and its music stand still while the Control Panel is open, and go on together from the same place.

### This game only

- The explosive on the oil rig goes off; before, its timer started and nothing more happened.
- The bar's music is the MT-32 version, as the rest of the game's; it played as AdLib with some instruments missing.
- In the GS/OS Finder the game's folder has its own picture.
- The volume box counts from 0 to 14, as the Control Panel does.

## 0.1

- First version: the game on the SCI-IIGS engine, with typed commands, menus and saved games.
- Saving and restoring use Apple's Standard File dialogs.
- The music and effects are the MT-32 version's, made for the IIGS.
