---
name: blood-video-edit
description: Edit video files from the command line with Blood's project editor (bloodshot project). Use for cutting, trimming, splitting, reordering or assembling clips, picture-in-picture, crops, previews and rendering a cut from a JSON timeline. Start here for any video editing task.
---

# Edit video with Blood

A cut is one small JSON file: media, clips, tracks and frame numbers. Commands read it and answer in JSON. Source files are never changed.

## Set up once

```sh
./scripts/bloodshot setup
./scripts/bloodshot build src/cli/project.blood    # makes ./target/project
```

`./scripts/bloodshot project <verb>` runs the same tool. Linux also needs FFmpeg 8+, Clang 19+, wgpu-native v29 and the libraries in [setup](../../docs/setup.md#linux-headless). Put `ffmpeg` 8 first on `PATH`: version 6 fails with `Option not found: reset_sar`.

## The loop

Work in `target/edit/`, which Git ignores. Media paths in a project are relative to the project file.

```sh
./target/project probe target/edit/a.mp4 target/edit/b.mp4
./target/project init target/edit/a.mp4 target/edit/b.mp4 --rate 60 --size 1280x720 -o target/edit/cut.json
./target/project apply target/edit/cut.json -o target/edit/v2.json --with-undo --ops '[
  {"op":"trim","id":"clip1","start":30,"end":210,"ripple":true},
  {"op":"split","id":"clip2","at":300,"new_id":"tail"}]'
./target/project inspect target/edit/v2.json --compact
./target/project still target/edit/v2.json --at f179 -o target/edit/before.png
./target/project still target/edit/v2.json --at f180 -o target/edit/after.png
./target/project render target/edit/v2.json --from 150 --to 210 -o target/edit/review.mp4
```

1. **Probe** first. Use the source's frame rate for the project. Phone video may be variable rate.
2. **Init** puts clips end to end as `clip1`, `clip2` and so on.
3. **Apply** takes a list of edits. All of them succeed or none do. It needs `-o` with a new file name; it does not edit in place. Keep each version.
4. **Look** at stills on both sides of every cut you changed. Open the pictures.
5. **Render** a short range, watch it, then render everything.

## Check the color tags first

```sh
ffprobe -v error -select_streams v:0 -show_entries stream=color_space,color_transfer,color_primaries -of default=nw=1 target/edit/a.mp4
```

If any line says `unknown`, renders can differ in color, because each render engine guesses in its own way. In one Mac test, the same green measured 172 in one export and 149 in another. Find out where the clip came from: the camera, app or screen recorder that made it. Most HD video is BT.709, but phone HDR, log footage and old SD video are not. Do not guess. When you know it is BT.709, tag a **copy** and edit that:

```sh
ffmpeg -v error -i target/edit/a.mp4 -c:v libx264 -crf 14 -preset medium -c:a copy \
  -vf setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv target/edit/a_tagged.mp4
```

This labels the picture; it does not convert it. It encodes again at high quality, so keep the original.

## Rules of the timeline

- Times are project frames. `end` is exclusive. The command line also takes `1.5s`, `f90` and `@marker`.
- `at` is the position on the timeline. `in` is the position in the source.
- Higher tracks cover lower ones. Each track holds one clip at a time. Audio from all tracks adds up.
- Ops run in order, so a later op sees the result of an earlier one. In the example, `clip2` starts at 180 after the ripple.

## Which op?

| I want to | Op |
|---|---|
| Shorten a clip and close the gap | `trim` with `"ripple":true`. `start` and `end` are timeline frames. |
| Cut one clip in two | `split` |
| Drop a shot into the middle | `insert`, pushes the rest later |
| Cover a stretch without moving anything | `add` on a higher track |
| Cut out a stretch | `lift`, with `"ripple":true` to close it |
| Move a cut but keep the total length | `roll` |
| Change which part of a source shows | `slip` |
| Move a clip between its neighbors | `slide` |
| Change any clip field | `set`. For one nested value, `patch`. |
| Name a moment | `marker`, tied to a clip edge so it moves with it |

`./target/project schema --section ops --pretty` shows one example of each. `schema --index` lists every section.

## Picture-in-picture

```sh
./target/project apply target/edit/cut.json -o target/edit/pip.json --ops '[
  {"op":"set","id":"clip2","fields":{"track":1,"at":60,"rect":[860,460,380,214],"fit":"cover","audio":false,
   "effects":[{"type":"frame","radius":18,"border_width":2,"border":[1,1,1,0.8],"shadow_alpha":0.35,"shadow_dy":6,"shadow_softness":12}]}}]'
```

`rect` is `[x,y,width,height]` in even pixels. `fit` is `contain`, `cover` or `stretch`.

## Slow push in

```sh
./target/project apply target/edit/cut.json -o target/edit/push_in.json --ops '[
  {"op":"patch","id":"clip1","props":{
    "transform.scale_x":[{"at":0,"value":1,"ease":"smooth"},{"at":120,"value":1.12}],
    "transform.scale_y":[{"at":0,"value":1,"ease":"smooth"},{"at":120,"value":1.12}]}}]'
```

Key times inside a clip count from the clip's start.

## When something fails

- `right clip has only 0 head frames`: the source has no spare picture on that side. Trim first.
- `provide --out for a new revision`: add `-o`.
- A guard error means the file changed since the edit was planned. Plan it again.
- The first Vulkan render on a machine can take half a minute while shaders compile. Later ones start in about a second.

## Next

[First cut from raw footage](../blood-first-cut/SKILL.md) · [whole folders](../blood-automate/SKILL.md) · [a full movie](../blood-movie/SKILL.md) · [Cut to music](../blood-beat-cuts/SKILL.md) · [captions](../blood-captions/SKILL.md) · [titles](../blood-titles/SKILL.md) · [transitions](../blood-transitions/SKILL.md) · [speed](../blood-speed/SKILL.md) · [color](../blood-color/SKILL.md) · [tracking](../blood-tracking/SKILL.md) · [sound](../blood-audio-mix/SKILL.md) · [delivery](../blood-delivery/SKILL.md) · [edit in code](../blood-edit-code/SKILL.md)
