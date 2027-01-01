# Space Quest III (IIGS) changelog

## 1.01 (1 January 2027)

### Engine changes (SCI-IIGS engine 1.01; every SCI0 game gets these)

- New screens appear sooner: their pictures are drawn beforehand and kept on the disk.
- Quit is now Option-Z, as in Sierra's own IIGS games (it was Ctrl-Q); the menu shows it.

## 1.0

### Engine changes (SCI-IIGS engine 1.0; every SCI0 game gets these)

- Shorter pauses when a long piece of MT-32 music starts: it is read from the disk beforehand, a little at a time. Most noticeable on the way into the black hole.
- Shorter pauses when MT-32 sounds follow each other quickly: the sound chip keeps several at once. Most noticeable when firing in the space battle.
- Choosing AdLib in the Sound menu no longer can freeze a real IIGS (seen in the junkyard at the start).
- AdLib music: drums and other short notes die away at the right moment, as on a PC's sound card; before, they rang on slightly too long.

### This game only

- Reworked the controls for the final space battle: the mouse moves the cross-hairs and its button fires. The direction keys and the space bar still work. The help text and the label under the FIRE button are updated to match.
- The music of the flight home ends by itself in the scene at Sierra's building; it used to start again and be cut off as the ship landed.
- The music at Sierra's building (MT-32) is in tune: the melody holds steady and the bass is no longer flat (sound 99).
- The ScumSoft offices have their background sound of typing with the MT-32 music; it was missing (sounds 102 and 103).
- The AdLib music is closer to the DOS version again: drums have their thump, their first click is as short as the PC's, and held notes buzz less.
- With the AdLib music, every sound that has a digital recording by Sierra now plays it (12 more: 33, 39, 44, 55, 65, 67, 74, 79, 80, 95, 96 and 97).

## 0.60

### Engine changes (SCI-IIGS engine 0.53; every SCI0 game gets these)

- MT-32 music with smooth fades no longer clicks in fast passages when the machine falls behind (heard at about 10 MHz with a stereo card).

### This game only

- The light speed sound no longer clicks as it starts.
- On the star map, "SCANNING SECTOR" no longer stays on the screen under other messages when Resume Scan is chosen quickly (a fault in the original game).
- Sound 46 plays as intended with the MT-32 music: most of its changing tones were missing from the game's data.
- With the AdLib music, sounds 89 (the snake eating Roger, now Sierra's digital recording) and 97 play again: they were silent.
- The AdLib music for a slow IIGS is made again, closer to the DOS version and lighter on the machine.
- The music on Ortega (sound 71) no longer crackles: high tones the MT-32 doesn't play are nearly gone, notes play in one piece and fade out instead of being cut off, and the rumble no longer clips in stereo.

## 0.51

### Engine changes (SCI-IIGS engine 0.52; every SCI0 game gets these)

- On a slow machine (a IIGS without an accelerator) a game that has lighter music plays that from the start.
- The Sound menu has the two kinds of music, with a tick at the one in use; you can change it at any time, also in a saved game from an earlier version.
- MT-32 music takes about 30% less of the processor's time and sounds the same, so the game runs more smoothly on slower machines.
- After restoring a game, all the words that room knows are understood at once; before, some only after leaving the room and coming back.

### This game only

- The lighter music is Sierra's AdLib music. At 2.8 MHz the opening, from the logo to the junk bay, takes just under 4 minutes; it took 5.
- With the AdLib music, seven sounds are silent (0, 30, 31, 32, 71, 82, 89), as on a PC with an AdLib card: Sierra made no AdLib version of them.
- On a slow machine the Sierra logo spells itself out letter by letter, as on a fast one; before, it appeared at once.
- The disk image is 12 MB; it was 32 MB.

## 0.50

### Engine changes (SCI-IIGS engine 0.50; every SCI0 game gets these)

- Music with many notes, as in Monolith Burger, keeps steady time; it slowed and then hurried, and the game slowed with it.
- A new screen opens in one go: its buttons no longer show before the rest of it, as on the Mallard's computer.
- Random events, such as who turns up and when, now differ each time you start the game, as in Sierra's original; before, every start gave the same ones in the same order, so Arnoid could seem never to come after you.
- Characters meant to move slowly do: some moved up to several times too fast, as Roger did when the snake swallows him.
- No white box where the pointer should be for a moment after saving or restoring.

### This game only

- Typing "look at pods" or "look at overhang" on Phleebhut now describes them. Because of a mistake in Sierra's game, it said it didn't understand.
- Space Quest III needs 1.25 MB of memory; 0.40 already did, though it was listed as 1 MB.
- A pod eating Roger (sound 82) has its rising hiss before the gulp, which was missing, and is no longer too loud.
- Fester's shop: his speech bubble says "(Press a key)" and any key closes it; before, only Return did.
- Arnoid outside the shop: his speeches say "(Press a key)" and any key moves on; before, only Return did. They still move on by themselves.
- Fester's shop: the point of his speech bubble comes and goes with the bubble; it lingered after it.
- The MT-32 music has its drums, which were missing: thirteen pieces redone, each drum recorded from the MT-32 and matched to it in tone and loudness.
  - Title (1), junk freighter (11), big feet (13), ScumSoft's hallway (14), Monolith Burger (16), star map (25), sounds 80 and 86, the Mallard's flight at the end (93), Sierra's offices (99), end credits (81).
  - Two sounds that are drums alone play as on the MT-32 instead of AdLib: the hollow under the chute (60) and one in the Mallard's flight at the end (94).
- The wind on Phleebhut plays on every outdoor screen but the snake's, also after Arnoid; in Sierra's game it stayed silent there.
- The snake on Phleebhut (sound 37) no longer echoes, and it rattles as on the MT-32.
- Phleebhut's wind (sound 22) is smoother, no longer drops out on the right, and no longer drowns the other sounds.
- The snake eating Roger (sound 89) has its grab at the bite, which was missing, and its full gulp.
- One effect on Phleebhut (97) takes less sound memory.
- The lightning by the ship (sounds 31, 32) is closer to the MT-32: no false hiss or clicks, and both are equally loud.
- The tractor beam in the opening (sound 87) is no longer far louder than the sounds around it.
- The sounds just after it (64, 65, 66) are a little louder.

## 0.40

### Engine changes (every SCI0 game gets these)

- No more small clicks when one sound cuts another off, or when music starts again after a sound.
- Pausing the game stops the music and sounds, and they go on from the same place.
- A sound that is one recording can repeat, and a loud one plays at full volume on both sides.

### This game only

- The snake on Phleebhut (sound 37) is redone from the MT-32: a bright hiss, as loud as it plays it.
- Fourteen sounds from Phleebhut's second half to the end (16, 26, 36, 44, 46, 48, 50, 51, 78, 81, 86, 91, 93, 99) are redone from the MT-32: closer in tone, better placed left and right, and nearer to its loudness.
- Three effects in the ScumSoft and arrival scenes (84, 85, 103) are no longer far too loud.
- The three sounds of the scene after the opening (64, 65, 66) are closer to the MT-32 and as loud as it plays them.
- ScumSoft's face scanner (sound 67) has the right tone, is no longer cut short and is no longer too loud.
- Arnoid landing and walking unseen (sound 58): the wind howls, both sides are even, the footsteps are clean and the last one rings out.
- Arnoid's music after the first light speed (sound 10): three instruments were flat, bright and hissy; they waver as on the MT-32 now.
- The screens that said "PRESS F6" (cockpit, Monolith Burger, Astro Chicken) name the IIGS's key: SHIFT+6.
- The light speed sound (sound 9) was a flat, hissy tone: it wavers gently now, as on the MT-32.
- The ship's engine starting (sound 40) was far too quiet, with a trill the MT-32 doesn't have: made again from clean rising tones.
- Sound 30 is redone from the MT-32: its hits stay in the middle and no longer ring like metal, and the violin doesn't hang on its top note.
- The ship flying to and from a planet (sound 38) is redone from the MT-32: fuller, even on both sides, and without the false hiss.
- The scanner's sound (the grid screen) is redone from the MT-32: no more crackle or jumping from side to side.
- The gun in the fighter battle was far too quiet: now as loud against the explosions as on the MT-32, and clearer.
- Sound 69 is redone from the MT-32: fuller, and its tone matches the MT-32's.
- Sound 22 (the wind) is redone from the MT-32: smoother, with less hiss.
- Sounds 27, 31, 32 and 33 (the explosion) are redone from the MT-32: no more crackle, wobble or hopping from side to side.

## 0.36

### Engine changes (every SCI0 game gets these)

- Music and sounds play at their right pitch again after the opening song; in 0.35 most were wrong, the pod's tune and Roger's wake-up music most of all.
- No faint extra tone under some notes at the start of a sound.
- Sounds that play a set number of times tell the game when they have finished, so a scene waiting for one goes on.
- Blocks of an old picture no longer stay on the screen when a scene draws its picture afresh.
- A typed line ending in a plural or a word with an ending ("look at guys") is understood; leftovers of an earlier line were read after it.
- After a long time going between busy rooms, message boxes and moving characters no longer stay behind on the picture.

### This game only

- In the GS/OS Finder the game's folder has its own picture.

## 0.35

- Stereo on a real IIGS: sounds on the left of the opening no longer cut off, and notes heard on both sides are as loud as they should be.
- The opening music and sound 14 are redone from the MT-32: its shimmering two-tone instruments, fuller bass and stereo; sound 14 no longer crackles.
- Stereo: music and sounds stay spread over both sides; one side could go quiet in busy moments.
- The volume box counts from 0 to 14, as the Control Panel does.
- The game and its music stand still while the Control Panel is open, and go on together from the same place.

## 0.34

- Busy scenes animate faster, and rooms change in about half the time; with enough memory a room you go back to appears almost at once.
- On a slow IIGS (no accelerator) the finished Sierra logo and the title appear at once, so the opening keeps closer to its music.
- The two tunes for when Roger dies are redone from the MT-32: no more crackle on a real IIGS, and the first one's chords have the MT-32's triple strike and pulse.

## 0.33

- The music and the game no longer slow down slightly at moments when MT-32 notes fade in or out.
- The game's volume setting and the Control Panel's are one: change either and both follow.
- Changing the volume in the Control Panel during the game works at once; 0 is silent.

## 0.32

- A sound or music interrupted by a more important sound carries on after it, as in the DOS version (the grabber's motor and the room's music went silent).
- Music that stops, pauses or changes with the scene fades out in a hundredth of a second instead of being cut dead, which clicked on a real IIGS.
- When a song ends, its last notes fade out instead of being cut off with a click.
- The sound of the pod crossing the screen in the intro, and the same tune at the start of the music after it, are redone from the MT-32: its own wobble (vibrato), and no more crackle or ticks, on a real IIGS too.
- A IIGS with less than 1 MB, or with too little memory free (a RAM disk), gets a message saying so and quits, instead of stopping with a red bar.
- Runs on a 1 MB IIGS, with the full MT-32 music.
- The music no longer stops (and scenes waiting on it no longer jump ahead) when a sound effect ends.
- Typed commands are understood again (in 0.3 and 0.31 every line got "Do me a favor and try rephrasing that thought").
- Fixed a freeze that could come about every 18 minutes of play (a looping sound's timer).

## 0.31

- Faster: characters keep their walking speed better when other animation is on screen (shared engine speed-up).

## 0.3

- Nine sound effects (18 19 54 56 57 75 76 88 90) play Sierra's own recordings, as with a Sound Blaster. These take far less sound memory than their MT-32 versions, so the room's music no longer has to reload after them.
- Light grey is a step darker ($999), for more contrast with white (a playtester found it too light).

## 0.2

- Closing a text box or menu no longer leaves the characters behind it erased (redrawn as Sierra's ReAnimate does).
- Pictures come on screen with Sierra's transitions (the logo's box opening from the centre, wipes, shutters, dissolves).
- MT-32 music: each song and sound gone through one by one against the real MT-32 (Munt) and corrected until it matches, fitted to the Ensoniq's 64K of sound RAM.
- Faster: cels drawn two pixels at a time, quicker picture unpacking and script variables (intro at 2.8 MHz: 13% less lag).
- Dialog icons are drawn (the Two Guys in the pause and quit boxes, and others).
- Quitting returns to the IIGS (Start Next Program screen or the Finder), as Space Quest II does, instead of hanging.
- Long inserted text in messages is no longer cut off at 40 characters.

## 0.1

- The pod-jolt music (song 64) and Roger's wake-up music (songs 65, 66) are quieter.
- The screen shakes when the pod is jolted, as on the PC.
- The Volume setting now works for the MT-32 music too.
- Real IIGS: the music no longer changes volume when the mouse moves.
- Scene picker for testing: hold Alt (Open-Apple or Option on a GS) as the game starts to jump to a screen of the opening.
- Joystick support: Action > Joystick (Ctrl J), as in Space Quest II for the IIGS.
