# Space Quest III (IIGS) changelog

## 0.36

- Music and sounds play at their right pitch again after the opening song; in 0.35 most were wrong, the pod's tune and Roger's wake-up music most of all.
- No faint extra tone under some notes at the start of a sound.
- Sounds that play a set number of times tell the game when they have finished, so a scene waiting for one goes on.
- Blocks of an old picture no longer stay on the screen when a scene draws its picture afresh.
- A typed line ending in a plural or a word with an ending ("look at guys") is understood; leftovers of an earlier line were read after it.
- After a long time going between busy rooms, message boxes and moving characters no longer stay behind on the picture.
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
