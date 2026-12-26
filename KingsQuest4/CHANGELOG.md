# King's Quest IV (IIGS) changelog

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
