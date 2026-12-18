# Kinanda — learn piano on a real piano

Kinanda is a free, open-source piano trainer in the style of Simply Piano. It listens to an
**acoustic or digital piano through the phone/laptop microphone** (no MIDI cable) and:

- recognises every key you press — single notes and chords (Free play names the chord too)
- **Learn mode**: the music waits until you play the right notes
- **Play in time**: metronome count-in, every note graded Perfect / Good / Early / Late / Missed
- rhythm lessons (clap or tap along), rests, eighth notes, 3/4 time
- right hand, left hand, and **both hands together** (practise each hand alone, then both)
- 7 levels: first keys → melodies → left hand → hands together → chords → hymn style (SATB) → scales
- stars and unlocking, speed control (50–120%), on-screen keys and computer-keyboard fallback
- **My songs**: type in hymns you are allowed to use (public domain, your own, or with permission),
  export/import them as a file to share with your choir
- installs on a phone like an app and works offline (Progressive Web App)

## Run it
The microphone only works over **https** (or `localhost`). Any static host works:

- **Cloudflare Pages**: Create project → Upload assets → drop this folder. You get an https link.
- **GitHub Pages**: push this folder to a repo, enable Pages.
- **On a laptop for testing**: `python3 -m http.server 8000` in this folder, then open http://localhost:8000

On the phone, open the link in Chrome → menu → **Add to Home screen / Install app**.

## Song format (My songs)
```
E4:3 q D4:2 q C4:1 h | C4+E4+G4 w | r q
```
note + octave (`C4` = middle C, `F#4`, `Bb3`), then length `w h q e s` (add `.` for dotted),
`+` joins a chord, `:3` is the finger number, `r` is a rest, `x` is a clap, `|` is optional.

## How the listening works
A 16384-point FFT of the mic signal is scanned for each piano note (C2–C7): a note counts when its
fundamental and overtones stand out as sharp peaks above the room noise. Overtone "ghost" notes are
removed, except notes the lesson is expecting (so octaves in both hands still count). A short
low-passed level detector finds the exact moment of each attack for timing grades. Calibrate room
noise and device delay in **Set up & calibrate**.

Known limits: very loud pedalled chords, out-of-tune pianos and noisy rooms reduce accuracy;
low bass notes played together with their own octave are the hardest case.

## Licence
MIT — see LICENSE. Built-in tunes are traditional or public domain (Beethoven's Ode to Joy) or
original practice pieces written for Kinanda.
