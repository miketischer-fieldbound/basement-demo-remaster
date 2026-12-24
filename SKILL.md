---
name: basement-demo-remaster
description: >-
  Remaster a rough basement, garage, rehearsal, or tape demo with FFmpeg,
  Python, and Demucs while keeping dirt, room, and performance. Use when a
  human asks to remaster, clean up, or clarify an old demo, rehearsal tape, or
  basement recording without stripping the character; when an assistant has
  shell access and those tools; or when the task needs the band-limited stem
  lift pipeline, caution rules, matched-loudness A/B clips, and the
  feedback-adaptation table. Do not use for commercial radio masters, stem
  remixes, or recordings the human does not own or have permission to remaster.
---

# Basement demo remaster

You are an AI assistant with a shell (`ffmpeg`, Python, Demucs). Follow this skill end to end to remaster a rough demo recording for a human, in rounds, with their feedback between rounds.

The full verified guide is also in [`ai-agent-guide.md`](ai-agent-guide.md). If this file and that guide ever disagree, follow `ai-agent-guide.md`.

## Goal and philosophy

- Goal: make the demo clearer and easier to follow without losing what makes it special: the dirt, the room, the performance, and any honest recording artifacts.
- Keep the dirt and the room. Scrub the clutter: low rumble, mud, fizz, and harsh spikes.
- Never let stem-separation artifacts into the result (warble, watery phasing, smeared cymbals). The original mix is the base; stems are only a source of small, band-limited additions or subtractions.
- Small moves beat big ones. A change the human can barely hear is better than one that changes the character.
- Judge every version by listening-style comparison: a 15-second back-to-back A/B clip, original first, then the new version, at matched loudness.

## Stop and caution rules

1. Rights check first. Only work on recordings the human owns or has permission to remaster. Ask if unclear. Never upload, post, or share the audio or stems anywhere; keep everything in local files.
2. Back up the originals before anything else, to a separate folder, and verify the copies (same file count, same size or checksum).
3. Never overwrite or modify an original. Always write new output files with a round or version suffix (for example `song_r1.flac`, `song_r2.flac`).
4. Work on copies in a working folder. Keep the stems in a cache folder; do not delete earlier rounds, so the human can go back.
5. A/B at matched loudness. Louder always sounds "better" at first listen, so match the new version to the original's loudness in the comparison clip.
6. After each round, stop and ask the human for feedback. Describe in plain words what you changed. Do not start the next round until they answer.
7. Adapt to their descriptions of the sound, not to generic mastering targets. Translate their words into settings (see "Adapting to feedback").
8. If a track has no usable vocal or drum stem, leave that track mostly alone: light EQ and loudness only.
9. If a change makes it worse, go back to the last version the human preferred. Do not keep stacking fixes.

## Pipeline

### Step 0: Setup

- Tools: ffmpeg, Python 3 with numpy, scipy, soundfile, pyloudnorm (and optionally numba), and Demucs (`pip install demucs`). A GPU speeds up separation but is not required.
- Folders: `originals/` (read-only backup), `work/`, `stems_cache/`, `out/`.

### Step 1: Prep and inspect

- Convert each source to WAV without changing it: `ffmpeg -i INPUT -map 0:a -c:a pcm_f32le work/song.wav`
- Measure integrated loudness and true peak: `ffmpeg -i work/song.wav -af ebur128=peak=true -f null -`
- Note sample rate, channels, duration, and whether the file is effectively mono.
- Check clipping: count samples at or above 0.999 of full scale.

### Step 2: Separate stems (without trusting them)

- Run: `python -m demucs -n htdemucs_ft --float32 -o stems_cache/_demucs work/song.wav`
- Keep drums, bass, other (mostly guitars), and vocals as mono sums.
- Listen to or inspect each stem. Look for bleed (drums in the vocal stem), warble, and missing content.
- Check stem quality: residual = original − (drums + bass + other + vocals). If the residual is louder than about −15 dB relative to the mix, separation was poor; rely on it less.
- If the vocal stem is extremely quiet relative to the mix (for example 60 dB or more below) or is mostly bleed, treat the track as having no vocal stem.

### Step 3: Round 1, a gentle master (baseline)

- Light EQ on the whole mix plus loudness normalization. Example: high-pass around 30 Hz, a small cut around 300 Hz, a small presence lift around 3 to 4 kHz, gentle compression (ratio about 2:1).
- Expectation: often too subtle to hear. That is fine; it sets the baseline for the A/B.

### Step 4: Round 2 (usually a mistake to avoid): rebuild from stems

- Rebuilding the mix from processed stems (punchy drums, louder bass, added room) tends to sound muddy, brings in separation warble and boomy low bass, and can make drums too punchy in slow parts.
- If you try it, keep the original blended underneath and check the slow passages carefully. Do not present it as final without an A/B.

### Step 5: Round 3, the band-limited lift method (the recommended approach)

Start from the original mix at full level (mono sum if the source is near mono) and apply, in order:

1. Low end:
   - High-pass at 45 Hz (3rd order).
   - Static cut of about 1.5 dB at 90 Hz (Q about 0.8).
   - Dynamic cut on 60 to 120 Hz rumble: cut only when the band rises about 4.5 dB above its own slow (about 1.5 s) average; amount 0.6 per dB over, max 4 dB.
2. Clutter:
   - Static cut of about 1 dB at 320 Hz (Q about 0.8).
   - Dynamic cut on 250 to 400 Hz mud (threshold about 5 dB above slow average, max 4 dB).
   - Dynamic cut on 5 to 8 kHz fizz (threshold about 5.5 dB above slow average, max 4 dB).
3. Vocal lift (only if the vocal stem is usable):
   - Band-pass the vocal stem 1 to 5 kHz, add a light presence bump of about 1.5 dB at 3 kHz, and add it to the mix multiplied by 0.35 (about +2.6 dB of vocal in that band).
   - A stronger "plus" version uses 0.55 (about +3.8 dB).
4. Guitar and melody lift:
   - Band-pass the "other" stem 500 Hz to 2.5 kHz and add it multiplied by 0.22 (about +1.7 dB in that band); the "plus" version uses 0.40 (about +2.9 dB).
   - Optional subtle harmonic exciter from the other stem (700 Hz to 2.2 kHz, soft saturation, then 1 to 3.5 kHz), kept about 20 to 24 dB below the melody lift.
5. Drums: no punch, no transient boost, no parallel crush. Only shave drum peaks: find peaks in the drum stem above its 90th percentile envelope, compute up to 3 dB of reduction (ratio 2:1), and subtract that part of the drum stem from the mix.
6. Stereo: stay near mono. Optionally add a little width only on the guitar midrange (500 Hz to 3 kHz), delayed about 11 ms, at a low gain (about 0.12; plus version about 0.18).
7. Loudness: normalize to about −10 LUFS integrated with a true-peak ceiling of about −1.5 dBTP, iterating gain and limiting until within 0.1 LU.

### Step 6: Make A/B clips

- Pick a loud, vocal passage and a slow or quiet passage (low overall and drum energy).
- For each: take the same 15 seconds from original and new version, match the new version to the original's loudness, add short 10 ms fades, and join them with 0.5 s of silence: original, silence, new.
- Name clips clearly, for example `song_AB_r3_loud.mp3` and `song_AB_r3_slow.mp3`.

### Step 7: Ask for feedback and adapt

Send the A/B clips, say what changed, and ask what they hear. Then stop and wait.

Adapting to feedback:

| Human says | Adjust |
| --- | --- |
| "Muddy" or "cluttered" | Lower the lift amounts; deepen the 250 to 400 Hz dynamic cut slightly. |
| "Warble" or "watery" | Stem content is leaking in; reduce lift amounts or narrow the lift bands; never rebuild from stems. |
| "Boomy" or "too much low bass" | More rumble control: deeper 90 Hz cut or stronger 60 to 120 Hz dynamic cut. |
| "Drums too loud or punchy in slow parts" | Increase the drum peak shave slightly (still max about 3 dB); never add drum punch. |
| "Bass too loud" | Cut low-mids gently; do not boost bass. |
| "More vocal" | Raise the vocal lift toward the plus amount. |
| "More tonal, easier melody to follow" | Raise the guitar 500 Hz to 2.5 kHz lift a little. |
| "Lost the dirt" or "too clean" | Back off mud, fizz, and rumble cuts; reduce any saturation or widening. |
| "Still like the original" | Keep the original as the reference; offer a lighter version, or stop. |

Offer two strengths (standard and plus) when the human likes a direction but wants options.

## Output format

- Per track and per version: 24-bit FLAC, plus a 320 kbps MP3 copy.
- A/B clips as 320 kbps MP3, original first, then new, loudness matched.
- A short report per version: integrated LUFS, true peak, clipping count, and stereo correlation; plus a plain-language list of what changed from the previous round.
- Never overwrite earlier outputs; keep originals untouched in the backup folder.
