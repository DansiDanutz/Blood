---
name: blood-audio-mix
description: Mix sound for a video in Blood. Use for adding music or voiceover, volume, fades, lowering music under speech, moving audio against picture, J and L cuts, loudness targets such as -14 or -16 LUFS, and checking clicks or clipping.
---

# Mix sound

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md).

## Add music and set levels

```sh
./target/project apply target/edit/cut.json -o target/edit/mix.json --ops '[
  {"op":"media","id":"music","path":"music.wav"},
  {"op":"add","clip":{"id":"song","src":"music","track":10,"at":0,"in":0,"duration":480,"video":false,
    "gain_db":-14,"fade_in":12,"fade_out":60}}]'
```

`gain_db` is one fixed value per clip. `-6` is about half the level. Fades are in frames and change only the sound, never the picture.

## Lower music under speech

Split the song around the speech and give the middle piece less gain:

```sh
./target/project apply target/edit/mix.json -o target/edit/ducked.json --ops '[
  {"op":"split","id":"song","at":120,"new_id":"song_low"},
  {"op":"split","id":"song_low","at":300,"new_id":"song_out"},
  {"op":"set","id":"song","fields":{"fade_out":0}},
  {"op":"set","id":"song_low","fields":{"gain_db":-24,"fade_out":0}}]'
```

The level steps at each split, so place splits in a breath or on a beat. For a smooth automatic dip, mix in code with `MixGraph`, where voice ducks music by itself: see [the sound guide](../bloodshot/references/sound.md#master-once). Bring that WAV back as one clip.

## Let sound lead or trail the cut

Give the sound its own clip, then move only its edge. This brings the next shot's sound in 20 frames early:

```sh
./target/project apply target/edit/cut.json -o target/edit/jcut.json --ops '[
  {"op":"set","id":"clip2","fields":{"in":30,"duration":270,"audio":false}},
  {"op":"add","clip":{"id":"clip2_sound","src":"src2","track":11,"at":280,"in":10,"duration":290,"video":false,"fade_in":6}}]'
```

Keep `in − at` the same for the picture and its sound (here 30 − 300 and 10 − 280), or lips drift. For offsets smaller than a frame, use `audio_offset_samples` at 48,000 per second.

## Loudness

```sh
./target/project loudness target/edit/mix.json --target -16 --ceiling -1
./target/project loudness target/edit/mix.json --target -16 --ceiling -1 --emit-ops \
  | ./target/project apply target/edit/mix.json -o target/edit/loud.json --ops -
```

- Set the target from the platform's own current spec. −14 to −16 LUFS is common for web video, and broadcast is lower.
- The gain moves everything together, so balance voice and music first.
- `limited_by` says a peak stopped it. Then use `--master-out target/edit/master.wav`, which adds a limiter and replaces the mix with one clip.
- Do not push a quiet, sparse track to −16. It raises the noise.

## Check

```sh
./target/project render target/edit/loud.json -o target/edit/loud.mp4
ffmpeg -v error -i target/edit/loud.mp4 -vn -c:a pcm_s16le target/edit/loud.wav
./scripts/bloodshot qa --audio target/edit/loud.wav --json
```

This reports loudness, true peak, clipping, clicks and hard starts or ends on the **encoded** file. It exits 1 when any check fails; read `checks` to see which. `sof_chop` or `eof_chop` means the sound starts or stops hard: fade the first and last clips that carry sound, not only the music. To compare speech with music, export them separately and use `--dialogue voice.wav --bed music.wav`. Numbers do not replace listening. If you cannot listen, say so.
