
# Sky Sonifier

>
> a browser app that lets you hear the solar system from your own spot on Earth: every body's synodic cycle transposed up by octaves into a tone, placed around your head where it really is in the sky, with MIDI out for everything.

## live link
https://andrewclaes.net/attachments/Sky_Sonifier_v0.1.html

## what
Sky Sonifier turns the sky into sound, from one live ephemeris:
- **pitch** · each of the ten bodies (Sun, Moon, Mercury to Pluto) sounds its synodic cycle as seen from Earth, multiplied by 2 to the power of the pitch octave. At real time and register 32 the Sun sits around 136.10 Hz, the tone of the year. Every tone follows the body's true momentary rate, so it drifts with the seasons, the orbits and retrograde loops.
- **space** · every body is placed where it actually is: real azimuth and altitude from your location, or the zodiac around your head. On headphones it uses HRTF binaural panning.
- **time** · the sky can run at real time or up to 2²⁶ times faster, forwards or backwards. Slow cycles become pulses with a downbeat on each conjunction; fast ones turn into tones.

The idea of hearing orbital cycles as octave-transposed tones comes from Hans Cousto's *Cosmic Octave*, the same source as the planet LFOs in AVShtml. Sky Sonifier takes it further: no averages, but the real sky at a real moment and place, as accurate as the astronomy allows.

Everything lives in **one HTML file**. It loads [Astronomy Engine](https://github.com/cosinekitty/astronomy) (VSOP87 and friends, about 1 arcminute) when there is an internet connection, and falls back on a built-in Keplerian approximation when there is not. Nothing you enter leaves the computer. It is made for Google Chrome; MIDI needs Chrome.

## user guide

### getting started
1. Click **Start listening**. Browsers only allow sound after a click.
2. Use headphones and choose **Headphones (HRTF binaural)** under *Output*, so you can hear where each body is. On speakers, choose **Speakers (stereo pan)**.
3. The clock at the top shows the current sky time. The default place is Antwerp.

### the wheel
The large wheel on the left is the sky around your head, in the chosen **listening frame**:
- **Sky (horizon)** · real azimuth and altitude from your place, with **Facing** south, north, east or west.
- **Chart (Ascendant left)** · the zodiac around you with the Ascendant on your left, like a horoscope chart.
- **Zodiac (Aries left)** · the zodiac in a fixed orientation, 0° Aries on your left.

### sky time
- **Pause**, **Reverse time** and **Jump to now**.
- **Sky speed** · runs the ephemeris 2ⁿ times faster (n from 0 to 26).
- **Register** · the pitch octave (0–36, default 32). Register 0 means one pulse per real synodic cycle. Integer registers above the sky speed keep the downbeats aligned. Fast cycles turn from pulses into tones between about 6 and 24 Hz.
- Sky time stays between the years 1600 and 2500, and bounces back at the edges.

### octave layout
- **True ratios (beats intact)** · every body at its real pitch. The beat between the Sun and an outer planet then equals that planet's own orbital frequency around the Sun.
- **Folded into one octave** · all tones moved into the same octave.
- **Spread for clarity** · bodies spread across lanes so they are easier to tell apart.

### start moment and place
- Set a **local date and time** and a **time zone**. Times convert with the historical rules of that zone, so old dates come out right.
- **Latitude** and **longitude**, or **Use my location**.
- **Go to this moment** jumps the sky there.
- **Natal anchor at this moment** · freezes the Ascendant of that moment (a birth time, for example) and switches to the chart frame, so the moving sky turns around a natal chart.

### sound
- **Volume** and **magnitude dynamics** · loudness follows each body's apparent brightness around its own mean; the slider sets how strongly.
- **Elongation** opens the timbre: close to the Sun a body sounds veiled, at opposition it sounds bright.
- **Retrograde** motion adds a slow shimmer and reverses the pulse envelopes.
- **Earth muffles bodies below the horizon** · bodies under your feet sound dampened.
- **Aspect chimes** · a chime when two bodies form an exact conjunction, sextile, square, trine or opposition.
- When the sky spins faster than hearing can follow, positions blur toward the centre.

### bodies
A table with every body: on/off, zodiac position, altitude, elongation from the Sun, magnitude, tone (Hz) and pulse rate. ℞ marks retrograde motion. Switch bodies off to listen to a smaller group.

### sky events
A running log of what happens in sky time: rises and sets, conjunctions and oppositions, stations, aspects.

### MIDI out
- **Enable MIDI**, choose an **output** and a **first channel**. Each body gets its own channel from there (Sun, Moon, Mercury … Pluto); aspects go to channel 16.
- **14-bit CC stream** · per body: direction (CC 16/48), elevation (17/49), ecliptic longitude (18/50), elongation (19/51), brightness (20/52) and synodic phase (21/53).
- **Event notes** · note 60 on the synodic downbeat (velocity 127) and the half-cycle (64), notes 36 / 48 for rise and set, note 72 for stations, notes 36–40 on channel 16 for exact aspects.
- **MIDI clock** · 24 ppqn, locked to the synodic phase of the body chosen under **Clock follows**, folded by octaves into 80–160 BPM with the downbeat on the conjunction. Start and stop follow play and pause.
- The full map is in the app under **MIDI map**. In an embedded view Web MIDI may be blocked: download the file and run it from localhost.

Settings (place, time zone, frame, sound) are remembered in the browser.

## version
**0.1** (2026). Released as a single file, `Sky_Sonifier_v0.1.html`.
This is the lite version of a more elaborate version that is currently being developed and will be shared at a later time.

