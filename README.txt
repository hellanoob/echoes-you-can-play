ECHOES YOU CAN PLAY: ALL THREE ROOMS
Jesse Xu, DIGF-5008


WHAT IS IN THE FOLDER

index.html, style.css, sketch.js   the hall: three cards, pick a room and press Enter
theremin/        Room 1, the same files as the Theremin sketch
trautonium/      Room 2, the same files as the Trautonium sketch
prototype-5/     Room 3, the same files as the Prototype 5 sketch

Each room is still its own page with its own Tap to start, so the camera, motion and sound work the same as they do on their own. Going into a room loads it; Exit leaves it and stops its sound and camera.

Getting out of a room:
  Exit, the first button in the room's corner
  "‹ All rooms" at the top of its start screen (also under How to play)
Both only show when the room was opened from the hall. A room opened on its own link looks exactly as before.


PUT IT ONLINE: TWO WAYS

1. GitHub Pages (the sure way, and one QR code for everything)
   Upload the whole folder as it is, keeping the three room folders. Nothing to edit. The hall's own address is the one link and QR code to share. On a laptop the hall shows its QR code at the bottom.

2. The p5 editor
   a) One sketch: make the three folders in the sketch (theremin, trautonium, prototype-5) and add each room's files to its folder, then the hall's three files at the top. I haven't been able to check that the editor serves an index.html from inside a folder, so test this before relying on it. If a room doesn't open, use b) or GitHub Pages.
   b) Four sketches: keep the three room sketches you have and make a fourth for the hall.
      In the hall's sketch.js, CONFIG.rooms: paste each room's Fullscreen link between the quotes.
      In each room's sketch.js, CONFIG.hub near the top: paste the hall's Fullscreen link, so Exit knows the way back.
      Not tested either: the editor runs each sketch inside its own frame, and it may stop a room from sending the whole window back to the hall. If Exit opens the hall inside the room's frame, or does nothing, go with GitHub Pages.


WHAT CHANGED IN THE ROOMS

Only the way out: an Exit button in the corner and "‹ All rooms" on the start screen (both hidden unless the room came from the hall), CONFIG.hub, and a few lines at the very end of each sketch.js. Nothing about how the rooms play changed.


TESTED

With a local server and fake taps, at laptop and phone sizes: the hall, entering each room, starting it, Exit back to the hall, "‹ All rooms" back to the hall, and a room opened on its own showing no Exit. All three rooms' own tests still pass. Not on a real phone yet, and not in the p5 editor.


PHOTOS ON THE CARDS

Room 1: RCA Theremin, about 1930, Kunstmuseum Den Haag. Photo: WikiSander, 2022, Wikimedia Commons, CC BY-SA 4.0.
Room 2: Mixtur-Trautonium, Musikinstrumenten-Museum Berlin. Photo: Morn the Gorn, Wikimedia Commons, CC BY-SA 3.0.
Room 3: a drawing, made for this page. A photo from SPARK would fit here later.


CHANGES FOR THE FINAL (26 NOVEMBER 2026)

From the class and Cindy's feedback: mapping, partial control, device detection, MIDI out.

Hall: a line and a scale bar saying the rooms go from the most direct control to the most abstract,
and one line per card on how direct that room's control is. A note at the bottom says what this
device can do (phone: camera, touch, tilt, shake; laptop: camera, mouse, and MIDI out in Chrome or Edge).

Room 1, Theremin: a MIDI out button, on a laptop in Chrome or Edge only (Safari and iPhones have no Web
MIDI, so the button stays hidden there). One note at a time, the glide as pitch bend (range 2
semitones, set the same in your synth). The volume hand goes out as CC 11 (expression), on its own
too, so you can link it in FL (right-click a knob, Link to controller, move only your left hand). While MIDI out is on, the room's own sound is muted. On a Mac with no MIDI port, turn on
the IAC Driver in Audio MIDI Setup. Settings: MIDI_OUT near the end of theremin/sketch.js.

Room 3, Prototype 5: opens in Three controls, one of each kind. DIRECT: shake the phone for the drop.
GESTURAL: hold the eyebrows to clear the swirl. INDIRECT: the brain waves play the melody on their own,
drag to nudge. The laptop, pads and watch are dimmed and play themselves. "All controls" in the top
bar opens the full rig as before. ?full=1 on the address opens straight into the full rig.

The files before these changes are in "_backup 2026-11-26". Don't upload that folder.

Tested in a headless browser with a fake MIDI port, at laptop and phone sizes. Not yet on a real
phone or with a real MIDI port.

Room 1, hand vibrato (26 Nov): the pitch hand's fingertips are followed too. A quick shake bends the pitch
with it, like vibrato on a real theremin, up to a semitone (made stronger 27 Nov); holding still or the tracker's own
jitter does nothing. It goes out over MIDI as pitch bend as well. Settings: shakeLow, shakeGain, shakeDead,
shakeMax in CONFIG at the top of theremin/sketch.js. Tested with fake hands, not yet with the real camera.
Room 1, MIDI vibrato (27 Nov): the VIBRATO knob's wobble now goes out over MIDI pitch bend too, same depth
and rate as the room. Before this only the hand shake went out, so with the knob up the synth stayed flat.

Room 1, smooth MIDI glide (27 Nov): MIDI out now holds one note in the middle of the range and sends
the whole glide as pitch bend, with a bend range of 24 semitones (MIDI_OUT.bendRange). Set the synth's
bend range to 24. In the three-octave range it never re-strikes; in the five-octave range it re-strikes
legato (new note on before the old note off), so a mono synth with glide slides instead of stepping.
A readout in the bottom-left corner shows the note, the bend and CC 11 while MIDI is on.

Room 1, MIDI link buttons (27 Nov): while MIDI is on, three buttons sit bottom-left: PITCH (note and
bend), VOLUME (CC 11) and VIBRATO (CC 1, how hard the pitch hand shakes, 0 to 127). They show the live
values. Click one and for 1.5 seconds only that control wiggles, so FL's "Link to controller" (or any MIDI
learn) catches the right one. The shake still goes out in the pitch bend as well; CC 1 is extra, to link
to anything (a filter, a synth's own vibrato depth).
Update the same day: four buttons now. VIBRATO AMOUNT (CC 1) is how much vibrato, held steady (the hand
shake, or the VIBRATO knob, whichever is more), for a synth's own vibrato knob like FLEX. VIBRATO WAVE
(CC 12) is the wobble itself, 64 in the middle, for a pitch or fine-tune knob on a synth with no vibrato
and no pitch bend. Link with your hands out of the camera: then nothing else moves while a button wiggles.
Pitch response (27 Nov): the pitch follows the hand much faster. In CONFIG: steady 0.1 to 0.8, follow
2.5 to 6, pitchSmooth 0.05 to 0.025, and the tracker median 5 frames to 3 (reachFrames). If the pitch
starts to jitter with a still hand, bring steady back down (try 0.4), then reachFrames back to 5.
VIBRATO AMOUNT (CC 1) now follows how hard the hand shakes, smoothed: up over about 0.1 s, down over
about 0.65 s, 0 when the hand is still, 127 for a hard shake. Tune with amountRise, amountFall,
amountStill and amountFull in MIDI_OUT. Simulated: still 0, small shake about 27, normal about 72, hard 127.
Shake detection rebuilt (27 Nov): VIBRATO AMOUNT was stuck high and rose when the hand only moved nearer
or further. Now the fingertips are measured in hand lengths, and it only counts as a shake when they
swing back and forth at least 2.5 times a second. Simulated: still, moving closer and a slow 1 Hz wave
all give 0; small, normal and hard shakes give about 0.25, 0.5 and 0.95 semitones. Settings: shakeWindow,
shakeMinHz, shakeDead, shakeGain in CONFIG. Not yet tried with the real camera.
VIBRATO AMOUNT removed (27 Nov): the hand shake now gives vibrato through the pitch bend on its own, so
the CC 1 button for FLEX's vibrato knob is gone. Three buttons remain: PITCH, VOLUME, VIBRATO WAVE (CC 12).
