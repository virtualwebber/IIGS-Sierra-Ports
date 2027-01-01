# King's Quest I (IIGS) changelog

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
- Random events now differ each time you start the game, as in Sierra's original.
- MT-32 music with many notes keeps steady time; it could fall behind and slow the game with it.
- Characters meant to move slowly do: some moved up to several times too fast.
- No white box where the pointer should be for a moment after saving or restoring.
- No more small clicks when one sound cuts another off, or when music starts again after a sound.
- Pausing the game stops the music and sounds, and they go on from the same place.
- Knocking on the gingerbread house's door no longer freezes the game.
- When the dragon's steam clears, no blocks of it stay on the picture.
- The game no longer freezes after about half an hour, when its memory was full; saved games from before still work. (Engine, but only King's Quest I needs it.)
- A typed line ending in a plural or a word with an ending ("look at guys") is understood; leftovers of an earlier line were read after it.
- After a long time going between busy rooms, message boxes and moving characters no longer stay behind on the picture.
- Stereo on a real IIGS: notes heard on both sides are as loud as they should be; they were too quiet, and soft ones nearly lost a side.
- Stereo: sounds that are a single recording are placed left and right as on the MT-32; before, they stayed in the middle.
- Stereo: music and sounds stay spread over both sides; one side could go quiet in busy moments.
- The game and its music stand still while the Control Panel is open, and go on together from the same place.
- Begin Game no longer stops the game on the title screen, which happened on many starts.
- Busy scenes animate faster, and rooms change in about half the time; with enough memory a room you go back to appears almost at once.

### This game only

- The game has AdLib music, made to sound as the DOS version does on an AdLib card.
- With the AdLib music, the seven sounds that have a digital recording by Sierra play it.
- In the GS/OS Finder the game's folder has its own picture.
- The castle gate closing, and its slam, sound much closer to the MT-32.
- Outside the castle gate the stream can be heard properly, and the birds are as loud as the MT-32 plays them.
- Sound 43: its second part has the MT-32's rough edge, not a plain deep tone.
- The music and sounds are the MT-32 version's now, birds outside the castle included.
- The disk image is 16 MB; it was 32 MB.

## 0.2

- The game's volume setting and the Control Panel's are one: change either and both follow.
- Changing the volume in the Control Panel during the game works at once; 0 is silent.
- Music interrupted by a more important sound carries on after it, as in the DOS version.
- Music that stops, pauses or changes with the scene fades out in a hundredth of a second instead of being cut dead, which clicked on a real IIGS.
- Needs 1.25 MB for now: with less memory free it says so and quits, instead of stopping with a red bar.
- Typed commands work again: the parser's word list wasn't loading, so nothing typed was understood (shared engine fix; 0.1 is affected).

## 0.1

- First build: boots to its title screen (Introduction, Begin Game, Credits, Continue Game); the music is the AdLib version's for now, Sierra's own IIGS (AGI) music to come.
- Project started: King's Quest I SCI (1990 remake, version 1.000.051) on the SCI-IIGS engine.
