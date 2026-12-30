---
name: blood-delivery
description: Export finished video from Blood. Use for YouTube, Shorts, Reels or TikTok versions, turning landscape into vertical, codecs, bitrate and file size limits, transparent video, flash safety and quality checks, and packaging a project to hand over.
---

# Deliver

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md).

## Make a vertical version

```sh
./target/project init target/edit/a.mp4 --rate 60 --size 1080x1920 -o target/edit/v0.json
./target/project apply target/edit/v0.json -o target/edit/vertical.json --ops '[
  {"op":"set","id":"clip1","fields":{"fit":"cover",
   "fit_align":[[{"at":0,"value":0.25,"ease":"smooth"},{"at":60,"value":0.75}],0.5]}}]'
./target/project still target/edit/vertical.json --at f30 -o target/edit/vertical.png
```

`cover` fills the frame and crops the sides. `fit_align` chooses which part shows, from 0 (left) to 1 (right), and the keys pan it. Use one number, such as `[0.3,0.5]`, for a still crop. If the subject is tracked, `follow --cover` writes these keys. Move titles and captions too: a landscape layout does not survive the crop.

For a blurred background instead of a crop, add the same source on a lower track with `"fit":"cover"` and a blur, and keep the top one on `contain`.

## Render

```sh
./target/project validate target/edit/vertical.json
./target/project render target/edit/vertical.json --from 0 --to 90 -o target/edit/final.mp4
```

| Need | Flags |
|---|---|
| Upload to most sites | default H.264 `.mp4` |
| Smaller file | `--codec hevc` |
| Hard size limit | `--codec hevc --max-bytes 25000000 --audio-kbps 96` |
| Chosen bitrate | `--video-mbps 16` |
| More editing later | `--codec prores -o out.mov` |
| See-through overlay | `--codec prores --transparent -o out.mov` |
| Image sequence | `--engine linear --codec exr -o frames` |

`--audio-kbps` works only with `--codec hevc --max-bytes`. Rendering refuses to overwrite; add `--replace` when you mean it. Check each platform's current size, length and safe-area rules rather than relying on memory.

## Check the file, not the project

```sh
ffprobe -v error -show_entries stream=codec_name,width,height,avg_frame_rate,color_space,nb_frames,duration -of json target/edit/final.mp4
./scripts/bloodshot qa --video target/edit/final.mp4 --json
```

1. Size, frame rate and length are what was asked for. Sound and picture have the same length.
2. `picture.passed` is true. It covers flashes; `black_head_frames`, `black_tail_frames` and `frozen_spans` show accidental black or stuck frames. Exempt a hold you meant with `--hold 27s..30s`.
3. Decode the first frame, the last frame and each cut, and look at them.
4. Watch it through once with sound. Say which parts you did not watch or hear.

A passing flash scan lowers the risk. It is not a medical guarantee.

## Hand over the project

```sh
./target/project package target/edit/vertical.json -o target/edit/handoff
./target/project verify-package target/edit/handoff
```

This copies the media, fonts and tracks into one folder with checksums. Whoever receives it opens `project.json`. Check that you may share the fonts and footage inside.
