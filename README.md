# Basement demo remaster

A repeatable, human-in-the-loop method for remastering rough tape, basement, or garage demo recordings with FFmpeg, Python, and Demucs.

This repository is method and workflow only. It contains no audio files, no stems, and no example masters. The goal is a recording that is clearer and easier to follow while keeping the dirt, the room, the performance, and any honest recording artifacts.

## Core philosophy

Keep the dirt. Scrub the clutter.

- **Dirt to keep:** grit, distortion, room sound, bleed, raw vocals, loose live timing, and other honest artifacts of the original recording.
- **Clutter to scrub:** low rumble, mud, fizz, harsh spikes, and drums that jump out in quiet passages.
- **Original mix as the base.** Stems from Demucs supply small, band-limited additions or subtractions on top of that mix.
- **Band-limited stem lifts only.** Add a filtered slice of a usable stem back onto the original. Do not rebuild the song from separated stems.
- **Matched-loudness A/B clips every round.** A 15-second comparison, original first, then the new version, at the same loudness. Louder sounds better on first listen even when it is not.
- **Small moves.** A change that is barely audible is better than one that changes the character of the recording.
- **Human feedback between rounds.** Describe what changed in plain words, then wait.

Rebuilding a mix from processed stems tends to sound muddy, introduce separation warble, add boomy low bass, and make drums too punchy in slow parts. The approach that held up was to leave the original mix in place and nudge it.

## Full course

The free course that this method came from, including the lessons, settings tables, and the same agent guide, is here:

[Remastering garage and basement demos with AI](https://cursor.com/canvas/store-abdd2d0d-140e-44bd-90cf-5e16bb204e74/558c2b0d-5843-4e37-bcb0-5596c66afd32)

## What is in this repository

| File | Purpose |
| --- | --- |
| [`README.md`](README.md) | Overview, philosophy, and quick start |
| [`ai-agent-guide.md`](ai-agent-guide.md) | Verified end-to-end pipeline for an AI assistant with a shell |
| [`SKILL.md`](SKILL.md) | Drop-in agent skill: when to use this method, caution rules, pipeline, and feedback table |
| [`LICENSE`](LICENSE) | MIT |

## Rights and handling

Only remaster recordings you made, own, or have permission to work on. Ask if that is unclear. Keep audio and stems in local files. Do not upload, post, or share someone else's music.

Back up the originals before any processing. Verify the copies (same file count, same size or checksum). Never overwrite or modify an original. Write every output with a round or version suffix, for example `song_r1.flac`.

## Tools

- **ffmpeg** — convert files, measure integrated loudness and true peak (`ebur128`)
- **Python 3** with `numpy`, `scipy`, `soundfile`, and `pyloudnorm` (`numba` optional)
- **Demucs** — `pip install demucs`; use the `htdemucs_ft` model. A GPU speeds up separation and is not required
- Headphones or decent speakers, and the original files left untouched

Suggested folders: `originals/` (read-only backup), `work/`, `stems_cache/`, `out/`.

## Quick start for humans

1. Confirm you have the right to remaster the recording.
2. Copy the originals into `originals/` and verify the backup.
3. Read the course if you want the lesson-by-lesson version, or follow [`ai-agent-guide.md`](ai-agent-guide.md) if you are running the commands yourself.
4. Convert a working copy to WAV, measure loudness, and inspect the file (sample rate, channels, duration, clipping).
5. Separate stems with Demucs. Listen to each stem. Treat a stem as unusable if it is mostly bleed, nearly silent, or if the four stems do not add back close to the original.
6. Round 1 is a gentle EQ and loudness pass. It is often too subtle to hear. That is expected; it is the baseline.
7. Use the band-limited lift method in the guide as the recommended pass: original mix at full level, then small filtered lifts and clutter cuts. A stem rebuild is the round to avoid as a master.
8. After every round, make matched-loudness A/B clips of a loud passage and a slow passage. Listen. Say what you hear in plain words (`muddy`, `warble`, `lost the dirt`, `more vocal`). Adjust from that, not from generic mastering targets.
9. Export each version as 24-bit FLAC plus a 320 kbps MP3, with new file names. Keep earlier rounds.

If you want an AI assistant to run the commands, give it the files and point it at [`ai-agent-guide.md`](ai-agent-guide.md) or [`SKILL.md`](SKILL.md). Example prompt:

```text
I have an old basement demo I want remastered. Keep the dirt and the room.
Scrub the clutter: rumble, mud, and harsh fizz. Do not make the drums punchy,
especially in the slow parts, and do not make the bass loud. I would like a
little more vocal and a melody that is easier to follow. Back up the originals
first and never overwrite them. After each round, send a 15-second A/B clip,
original first, then the new version, at matched loudness, and wait for my
feedback. Follow ai-agent-guide.md.
```

## Quick start for AI assistants

1. Load [`SKILL.md`](SKILL.md) or follow [`ai-agent-guide.md`](ai-agent-guide.md) end to end.
2. Check rights, back up originals, and work only on copies.
3. Run the pipeline in rounds. After each round, write new outputs, make matched-loudness A/B clips, describe what changed, and stop until the human answers.
4. Adapt to the human's description of the sound using the feedback table in the guide. If a change makes the recording worse, return to the last version they preferred.
5. Keep audio and stems local. Do not upload or share them.

`SKILL.md` is the drop-in skill file. `ai-agent-guide.md` is the same verified pipeline in guide form.

## Pipeline at a glance

1. **Setup** — tools and folders.
2. **Prep and inspect** — WAV copy, loudness, true peak, clipping, mono check.
3. **Separate stems without trusting them** — Demucs `htdemucs_ft`, residual check, bleed check.
4. **Round 1** — gentle full-mix EQ and loudness. Baseline only.
5. **Round 2** — rebuilding from stems is usually a mistake. Avoid it as the master.
6. **Round 3** — band-limited lift method: rumble and mud control, vocal and guitar lifts from usable stems, drum peak shave only, stay near mono, loudness around −10 LUFS with true peak around −1.5 dBTP.
7. **A/B clips** — 15 seconds, original then new, matched loudness, loud passage and slow passage.
8. **Feedback** — stop, ask, adapt.

Exact settings, caution rules, and the feedback-adaptation table are in [`ai-agent-guide.md`](ai-agent-guide.md) and [`SKILL.md`](SKILL.md).

## License

[MIT](LICENSE)
