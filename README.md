[README.md](https://github.com/user-attachments/files/24370458/README.md)
# Voice Trainer v0.8.0 for Flipper Zero

Voice feminization training app - 9 exercises with visual guides.

## What's New in 0.8.0

**Warmup Redesigned:**
- Jaw circles: 15s total, 4 rotations with "SWITCH" between clockwise/counter
- Tongue: Clear instructions - UP, MID, DOWN, POKE L, PULL R
- Lip trills: 2 sets with 3-second countdown rest between

**Exercises Updated:**
- Light Onset (was Whisper-Voice): 1 min, two techniques - hee..hee..Hee + eh-heh-eh-heh
- Resonance: 1 min with animated waveform showing mmm→me-me transitions
- Larynx Lift: Three sound variations - kee-kee, ee-AH, ae-AH
- Pitch Glide: 1 min (was 2)
- SOVT: 1 min with bubble animation

**Content Expanded:**
- 18 sentences (randomized, shows 8)
- 9 trap words (removed "no") - 10 presses per word to progress
- 30 Harvard sentences (randomized, shows 10)

**Quality of Life:**
- Instructions numbered (01:, 02:, 03:)
- All text centered
- Sound freezing on skip FIXED

## Controls
- **OK (short):** Advance / cycle / count press
- **OK (long 1s):** Skip exercise
- **Back:** Exit

## Build

```bash
pip install ufbt
cd voice_trainer_flipper
ufbt
```
