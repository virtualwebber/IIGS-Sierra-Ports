# Space Quest I enhanced (IIGS) changelog

## 0.4

### Engine changes (every SCI1 game gets these)

- A long sitting no longer runs out of memory: characters' pictures not used for a while make room for new ones.
- Saving with a full disk no longer destroys the saved game of that name: the old one stays until the new one is whole.
- A saved game cut off by a full disk is refused with a message; restoring one stopped the game.
- Restoring many times no longer fills the memory kept for pieces of picture, which stopped the game with an error.
- After a quarter of an hour of play a character could leave a ghost behind, or lose its background.
- Jumps to the side go to the side and land; they went straight up and never ended (Space Quest I: the opened trunk on the Deltaur).
- No white box where the pointer should be for a moment after saving or restoring.
- Pieces of an old picture can no longer be put back on a new one. (Seen in King's Quest V.)
- A long game no longer runs out of room for the pieces of picture saved under characters, which would have stopped it with an error.
- Stereo on a real IIGS: notes heard on both sides are as loud as they should be; they were too quiet, and soft ones nearly lost a side.
- Quitting stops every sound interrupt first, so none is left over for the next program.

### This game only

- In the GS/OS Finder the game's folder has its own picture.
- Music keeps its soft and loud passages; it played too loud and flat.

## 0.3

- The game and its music stand still while the Control Panel is open, and go on together from the same place.
- Much faster: busy rooms and the intro run up to seven times as fast, most rooms more than twice; walking may be quicker too.
- Stereo, for a IIGS with a stereo card: the instruments are placed left to right as on the MT-32, always on.
- Colours move in the later rooms too: both hyperspace flights, the exploding ship and the glowing eyes in Droids-B-Us.
- Music and sound effects in the whole game, close to a Roland MT-32, played by the IIGS's own sound chip; only the intro and the first rooms had any.
- Several sounds play at once: the music, a room's sound and effects no longer cut each other off.
- The music carries on where it was after a saved game is restored.
- Roger and the other characters have their own colours in every room, also in the spacesuit and the red uniform; past the first rooms they were mostly grey.

## 0.2

- Engine: a colour an actor brings along is matched to the screen's palettes when it first appears (King's Quest V's later rooms).
- Engine: a second picture drawn over the first no longer upsets the colours of what is drawn after it.
- Engine: pictures inside message boxes are drawn (King's Quest V's talking faces).
- The save and restore boxes are readable in every room, in the grey of the game's own windows; in some they were black or in odd colours.
- No flash of colour when the save or restore box closes.
- Restore Game no longer writes the window list over the engine's own code (King's Quest V crashed).
- The game's volume slider works, and it and the Control Panel's Sound volume are one: change either and both follow.
- F2 turns the sound off, and on again at the volume it had.
- Changing the volume in the Control Panel during the game works at once; 0 is silent.
- Engine: a script that moves the pointer gives its place in the current window, as in Sierra's interpreter (King's Quest V's sliders).

## 0.1

- The game itself on the SCI1-IIGS engine, replacing the slideshow: the whole intro, then the Arcada's first
  rooms.
- Skip the introduction: click during the intro for Sierra's skip / watch / restore dialog.
- Walk Roger with the mouse, with Sierra's own path-finding.
- The icon bar (move the pointer to the top of the screen), the inventory and the control panel.
- Save and restore through Apple's Standard File dialogs; restart and quit.
- The intro's theme plays as the MT-32 plays it, streamed from disk in time with the game.
- Room 4's music and sound effects play (MT-32 renders and SQ1's own digital samples). Other rooms are silent for now.
- Faster: room 4 with Roger walking went from 114 to about 45 ms a game cycle at 12 MHz.
- Windows, dialogs, the inventory and the icon bar in their own greys on every screen; the pointer in black, white
  and grey.
- Roger's hair, face and shirt keep their colours wherever he walks in rooms 3-5.
- No more wrong-colour flashes between pictures, and no whole-screen blink when the countdown starts.
- No more ghosts or missing body parts as Roger walks past things, and no actors vanishing when the countdown box
  moves sides.
- The pointer no longer flickers.
- No more stops when loading a script after the intro or leaving room 4: the game kept too many files open.
- The game clock runs on the IIGS's sound chip timer, so timed scenes play at the right speed.

## Slideshow

- A slideshow of the SCI1 (VGA) work: the four intro pictures and a tour of twelve screens from the game,
  converted to the IIGS's super hi-res (16 palettes of 16 colours, chosen on the PC).
- SQ1's intro theme as the MT-32 plays it, rendered on the PC and streamed from disk, looping back to the song's
  own loop point as the game does.
- Any key or click shows the next picture; Esc quits. Runs on a 12 MHz IIGS with 4 MB.
