# Track Meet songs

Every song Claude writes for Track Meet lives here as one `.json` file and is listed in `index.json`
(newest first). The app's **Files → Songs from Claude** reads `index.json`.

To open a song straight from a link: `https://shawnchiki.github.io/instruments/track-meet/?song=seesaw-shuffle.json`

## Song file format (`trackmeet-1`)

```json
{
 "format": "trackmeet-1",
 "title": "Seesaw Shuffle",
 "version": 1,                      // goes up by one each round of changes with Claude
 "by": "Claude",
 "prompt": "what Shawn asked for",
 "bpm": 96,
 "timeSig": [4, 4],
 "key": "D dorian",
 "swing": 0.2,                      // 0 = straight, 0.34 = full triplet swing on the 8ths
 "bars": 32,
 "sections": [{"name": "Intro", "bar": 1, "bars": 4}],
 "tracks": [
  {"name": "Drums", "sound": "drums", "color": "#FF2E3E", "vol": 0.85, "pan": 0, "reverb": 0.15,
   "notes": [[0,36,0.5,112], ...]}  // [start beat, MIDI pitch, length in beats, velocity 1–127]
 ],
 "history": [{"version": 1, "by": "Claude", "note": "what changed"}]
}
```

- Beats are quarter notes counted from the start of the song (bar 1 beat 1 = 0). In 7/8 a bar is 3.5 beats.
- Track numbers in the app (T1, T2, …) are just the order of `tracks`.
- Sounds: `drums`, `bass`, `sub`, `keys` (electric piano), `organ`, `pad`, `strings`, `lead`, `pluck`, `bells`, `vibes`.
- Drum pitches are General MIDI: 36 kick, 38 snare, 37 rim, 39 clap, 42 closed hat, 44 pedal hat, 46 open hat,
  49 crash, 51 ride, 41/43/45/47/48/50 toms, 54 tambourine, 56 cowbell, 70 shaker.
- `"edited": true` means Shawn changed it in the app; the file he sends back is the one to build on.
