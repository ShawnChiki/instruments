# Instruments

Phone-first web instruments. Open them on an iPhone from GitHub Pages: https://shawnchiki.github.io/instruments/

## Track Meet (`track-meet/`)

A song workshop shared with Claude. Claude writes songs as MIDI-style tracks; this app plays them with its own synths and lets you edit them like a small Ableton. Works on phones (sideways is best) and computers.

1. **Ask Claude for a song** in chat: tempo, time signature, style, mood, length, instruments. It's added to `track-meet/songs/` and shows up in **Files → Songs from Claude**.
   The top bar shows the tempo: tap − / +, or drag the number up and down while it plays.
2. **Arrangement (top):** one lane per track, each with a big number (T1, T2…) and bar numbers along the top, so a screenshot with a circle on "T3, bars 9–12" is exact. Tap a track to see its notes. Drag across bars to select them; drag on the bar numbers to loop; tap the coloured section strip to jump. M / S mute and solo. Pinch or − + Fit to zoom.
3. **Notes (bottom):** a piano roll. Tap an empty spot to add a note, drag a note to move it, drag its right end to stretch it, double-tap to delete. Dup, Del, Grid and a loudness slider for selected notes. Drums show as named rows (Kick, Snare, Ride…).
4. **Copy for Claude** (under the arrangement, in Export, or the right-click dial) copies the song, the selected bars/notes and, if you edited anything, your whole song file, ready to paste into the chat.
5. **Sounds:** 909, 808 and soft drum kits; acid 303 (overlapping notes slide, loud notes accent), FM bass, reese, 808 sub; FM electric piano, FM mallet, FM bells, vibes, organ, pluck; square, FM, supersaw and fuzz leads; warm pad, strings, a granular cloud; and granular vocal chops whose vowel follows the note name. Every track has Dark/Bright, Drive, Echo (tempo-synced) and Reverb.
6. **Odd meters:** the Song tab's Feel box sets how a bar is grouped (15/16 as 4+4+4+3, 11/16 as 3+3+3+2…). The piano roll draws those groups, and swing can work on 8ths or 16ths, counted from each bar line.
7. **Left rail tabs:** Song (title, tempo, time signature, feel, key, swing, echo length, length, sections, the prompt and version history), Tracks (sound, volume, left/right, tone, drive, echo, reverb, add / reorder / delete), Files (songs from Claude, your saves, lock, open .json or .mid), Export (.mid for Ableton, .wav for the Movie Magic jukebox, the song file) and About.
8. **On a computer:** Space plays, Ctrl+Z / Ctrl+Y undo and redo, Delete removes notes, Ctrl+D duplicates, arrow keys nudge notes, drag empty space to box-select, Ctrl+scroll zooms. Right-click for the quick dial.

The song format is described in `track-meet/songs/README.md`. The current song is kept on the device between visits.

## Ball Pit (`ball-pit/`, formerly Sunspot)

A voice-chop arpeggiator made for DAFA NATION. Each chop is a glossy ball coloured by its note, on a playground rubber floor. The old black sun look is still in the Space tab. The old `sunspot/` link redirects here.

1. **Voice tab:** record up to 30 seconds of talking, singing or rapping, or upload your own audio (or a video's sound). The recording is cut at every transient, and each chop becomes a dot. Left to right is time and low to high is pitch. Each ball's colour is its note; balls with a white ring are breaths, hits and S sounds.
2. **Hold a finger near the dots** and the arpeggiator cycles through the nearest ones. Two fingers play two clusters. Hold keeps it going after you let go.
3. **Tone tab:** the Tone dial fades from raw voice to resonators ringing at each chop's note. Snap retunes the chops to a key, and "Find key from voice" picks the key for you.
4. **Effects pad** (turn it on in the Space tab): a second pad on the bottom third. Up and down changes speed and pitch, left is stutter and right plays full chops. It stays where you leave it; tap the middle dot to reset.
5. **Synth tab:** a synth doubles every chop's note (Glass, Saw or Sub).
6. **Saves tab:** save the current voice with all its settings, then **Load** it later, or use **Settings** to copy just the knobs onto a new voice. "Turn all effects off" goes back to the raw voice.
7. **Squash** (Space tab): a compressor that makes quiet chops louder and the whole thing punchier. A limiter keeps it from clipping.
8. **Red button:** records your jam to share.

Effects (Tone, Snap, Synth, Echo, Reverb) start off.

The last recording is kept on the phone between visits.

## Substellar (`substellar/`)

A phat mono synth in the style of the Moog Sub Phatty, dressed in psychedelic deep space. Best with the phone turned sideways.

1. **Play the keys** at the bottom. Slide your finger for legato runs. OCT UP / DOWN shift the range, and HOLD keeps the last note ringing while you turn knobs.
2. **BEND** springs back to the middle. **MOD** stays where you leave it and adds LFO wobble.
3. **Left rail tabs:** Oscillators (two morphing waves, 16'–2' octaves, detune, hard sync), Mixer (osc 1, osc 2, sub, noise), Ladder Filter (cutoff, resonance that self-oscillates, drive, envelope amount, key track, 6/12/18/24 dB slope), Envelopes (filter and volume ADSR), LFO Wobble (six shapes up to 100 Hz, sent to pitch, filter or wave), Play (glide, legato, bend range, volume, MIDI), Space (ping-pong echo and cosmic reverb), and Sounds (10 presets plus BIG BANG random).
4. **Knobs:** drag up or right to turn up. Double-tap to reset.
5. **On a computer:** keys A–K play, Z / X change octave, and a MIDI keyboard works in Chrome (CC1 = mod, CC74 = cutoff, CC71 = resonance).

Your last sound is kept on the device between visits.

## Grist (`grist/`)

A two-finger granulator for your voice. Turn the phone sideways: the whole screen is your recording.

1. **Voice tab:** record up to 30 seconds, upload audio, or try the demo voice. The white lines are the chops, cut at every hit and syllable.
2. **Hold two fingers on the wave.** The left finger is the start of the loop and the right finger is the end. Slide the left finger up for a longer fade in, and the right finger up for a longer fade out.
3. **Add a third finger anywhere** to bend the pitch: middle of the screen is normal, up is higher, down is lower. Let go and it springs back with a wobble.
4. **Lift one finger** and its edge stays put, so you can move the other one on its own. **One finger alone** scrubs a frozen cloud of grains at that spot.
5. **Magnet** (rail) snaps your fingers onto the chops. **Lock** (rail) keeps the sound going after you let go.
6. **Fingers tab:** change what each finger's up/down does (fade in, fade out, pitch, grain size, spray, tone, speed), the pitch range, swoops vs notes vs pentatonic, and whether pitch springs back.
7. **Grains tab:** loop through the window or scatter in it, speed, reverse, grain size, density, spray, tone. **Space tab:** echo and reverb (off to start).

On a computer, click and drag across the wave to set a window. The last recording is kept on the device between visits.

## Sunspot XR (`sunspot-xr/`)

Sunspot for the Meta Quest, played with your hands (controllers work too). Open it in the Quest browser and tap **Enter XR** to see the suns in your room, or **VR instead** for the black-sun space.

1. **Rec** (top of the menu): talk, sing or rap for up to two minutes. Each recording is added as a new take and the cloud re-sorts around all of them (or set it to replace). Switch takes on and off, delete them (Undo brings them back) and colour the suns by take in the Voice tab. A see-through microphone appears in your hand while it records. Each chop becomes a sun; up is higher pitch and similar sounds float together.
2. **Modes** (top of the menu):
   - **Pinch:** the nearest suns play as an arpeggio until you let go.
   - **Sphere:** the gap between thumb and index finger is a sphere and every sun inside plays. A quick pinch drops it where it is. Quick-pinch a dropped sphere's centre to delete it, hold the centre to move it, or pinch its edge to resize it.
   - **Fingers:** one note per finger you hold out, on the sun nearest each fingertip. Each hand can play its own phrase (2 against 3) or both hands together.
   - **Pluck:** pinch near suns to grab their strings, pull back, and let go to twang them.
   - **Percussion:** tap suns with any fingertip.
   - **Path:** pinch tight and draw through the suns. Paths keep the timing you drew, snapped to the beat grid with a loop of 1, 2, 4, 8 or 16 beats (or free, or even steps), each with its own volume fader in the Paths tab.
3. **Lock** (on to start) stops a fist from grabbing the suns. Turn it off to grab with a fist and stretch with two. **Bring here** puts the suns back in front of you. **Undo** and **Erase** work on paths and dropped spheres.
4. **Header (every tab):** pause / play, tempo − and +, and Tap. The Arp tab also has **Click tempo**: click your tongue into the mic on the beat.
5. **Jam tab:** host a jam and read out the 4-digit code, or type a code to join. Everyone pinches the same 3 real spots in the same order (say, three table corners) to calibrate, then you see each other's head, hands and suns in the room. Height comes from each headset's floor; if things are still off, nudge height and turn. You hear each other live, tempo and play/pause are shared, and everyone's beats line up. Send your voice so the others can play it too.
6. **Left rail tabs:** Voice, Arp, Tone, Synth, Space (echo synced to the tempo with repeats, tone and ping-pong; room; menu shape: wide at the bottom or tall at the side), Paths and Jam. Pop-ups are off unless you turn them on.

The last recording and your paths are kept on the headset between visits.

## Jackpot XR (`jackpot-xr/`)

A Eurorack-style modular synth you patch with cables. It's made for the Meta Quest (MR or VR) and also works on phones and computers. Nearly everything is explained with pictures instead of words.

1. **The case:** two rows of modules. Top row: Clock, 8-step Sequencer, LFO, two Envelopes, Mixer. Bottom row: two Oscillators, Filter, two VCAs, Scope, Output. Every label is an icon. The icons at either end of a knob show what turning it all the way down or all the way up does.
2. **Signal colours:** red = audio, yellow = pitch, blue = gate/clock, green = modulation. Outputs sit on a coloured plate; inputs have a coloured ring. Each output has an LED that shows its level.
3. **Cables:** pull a cable from an output and drop it on an input (or start from an input). Pick up a plugged-in end to move it, or drop it in the air to remove it. One output can feed many cables. Beads move along every cable from the output to the input, replaying the signal, so clock pulses hop down the gate wires in time with the tempo.
4. **Screens:** every module has a live screen. The Oscillator shows its wave and pitch, the Filter its curve with input vs output, the Envelope its shape with a dot riding it, the Sequencer its steps, and the Clock its four pulse lanes. Point at a knob and the part of the screen it changes lights up.
5. **Peek:** point at any jack to see a bubble with the live signal there. The eye tab can also show a bubble over every cable, light up matching inputs while you carry a cable, and turn the beads on or off.
6. **Patches tab:** six classic patches, shown as little module chains. ⚡ loads one instantly. The steps button builds it one cable at a time: a ghost cable and a ghost plug show where the next cable goes, and the next one appears when you plug it in.
7. **Quest controllers:** the icons are on the buttons themselves. Trigger = patch / turn a knob (twist your wrist or move up and down) / press. Right stick left-right fine-tunes the knob you point at. A = remove the cables at that jack, B = play/pause, X = undo, Y = redo. Left trigger in the air shows or hides the menu above your left hand. Grip = carry the case; both grips = scale it and turn it (you grow or shrink). The Space tab has MR/VR, case sizes and "bring it here".
8. **Phone / computer:** drag from jack to jack, drag knobs up and down, and drag empty space to orbit. Space = play/pause, Ctrl+Z = undo, Delete = remove the cables at the jack under the mouse.
9. **Multiplayer (players tab):** the crown hosts and shows a 4-digit code; others type it in. Everyone patches the same case and runs the sound on their own device, on a shared clock. You see other people as blockheads (the host wears a crown) along with their lasers and the cables they're carrying. Phones and computers keep their own free view, and the eye button shows a headset player's view.

The patch is kept on the device between visits.
