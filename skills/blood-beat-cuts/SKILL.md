---
name: blood-beat-cuts
description: Cut video to music with Blood. Use for finding beats, tempo, silences or peaks in audio, placing cuts on the beat, making pictures pulse with sound, and measuring whether cuts and hits line up.
---

# Cut to the beat

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md).

## 1. Find the beats

```sh
./target/project landmarks target/edit/music.wav --rate 60
```

Use the **project's** frame rate. `cuts` lists frames with a kind and a strength from 0 to 1. `silences` and `tempo` are there too. One call covers up to 300 seconds; use `--from` and `--to` for longer songs.

Do not cut on every beat. Pick the strong ones, then hold through a few to let a shot breathe. Save the hardest change for the drop.

## 2. Put the cuts there

At 120 BPM and 60 fps a beat is 30 frames. This changes shot every second beat:

```sh
./target/project apply target/edit/cut.json -o target/edit/beat.json --ops '[
  {"op":"media","id":"music","path":"music.wav"},
  {"op":"set","id":"clip1","fields":{"duration":60,"audio":false}},
  {"op":"set","id":"clip2","fields":{"at":60,"in":10,"duration":60,"audio":false}},
  {"op":"add","clip":{"id":"c3","src":"src1","track":0,"at":120,"in":200,"duration":60,"audio":false}},
  {"op":"add","clip":{"id":"c4","src":"src2","track":0,"at":180,"in":120,"duration":60,"audio":false}},
  {"op":"add","clip":{"id":"song","src":"music","track":10,"at":0,"in":0,"duration":240,"fade_out":30,"video":false}},
  {"op":"marker","name":"drop","clip":"c3","edge":"start","offset":0}]'
```

- Take cut frames from `landmarks`, not from adding a rounded beat length. Rounding drifts.
- To change what a shot shows without moving its cut, use `slip`. Aim for the action to land on the beat.
- If the song does not start at timeline frame 0, add its `at` minus its `in` to every landmark frame.

## 3. Make a picture pulse

`audio-keys` turns loudness into keyframes:

```sh
./target/project audio-keys target/edit/music.wav --rate 60 --from 0 --to 60 --range 1 1.06 --release-ms 140
```

Paste `keys` into both `transform.scale_x` and `transform.scale_y` with a `patch` op. The same keys drive `effects[0].intensity` on a glow, or opacity. Keep the range small. Large pulses on every beat tire the viewer, and bright flashes can be unsafe.

## 4. Measure the result

```sh
./target/project render target/edit/beat.json -o target/edit/beat.mp4
ffmpeg -v error -i target/edit/beat.mp4 -vn -c:a pcm_s16le target/edit/beat.wav
./scripts/bloodshot qa --video target/edit/beat.mp4 --sync target/edit/beat.wav --json
```

Read `sync`. `matched` should equal `cuts`. `offset_ms` below zero means the cut leads the sound. Within one frame (17 ms at 60 fps) is on the beat. Fast cutting can also flash: check `picture.passed` and `flash_spans`.
