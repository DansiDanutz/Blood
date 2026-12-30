---
name: blood-captions
description: Add captions or subtitles to video with Blood. Use for SRT files, word-timed transcripts, karaoke-style word highlights, caption position and size, vertical video captions, and correcting captions after an edit.
---

# Caption a video

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md). Blood places captions. It does not transcribe speech, so bring an SRT or a transcript with word times.

## From an SRT

```sh
./target/project captions target/edit/cut.json --input target/edit/cc.srt --prefix cc --track 5 --emit-ops \
  | ./target/project apply target/edit/cut.json -o target/edit/captioned.json --ops -
./target/project still target/edit/captioned.json --at f60 -o target/edit/caption.png
```

Leave off `--emit-ops` first to read the plan: number of cues, two-line cues and gaps.

## Word by word

The transcript is `{"words":[{"text":"Cut","start":0.5,"end":0.8}, ..]}`, in seconds on the **project** timeline.

```sh
./target/project captions target/edit/cut.json --input target/edit/words.json --prefix kw --track 5 \
  --active-color '#FFD400' --emit-ops \
  | ./target/project apply target/edit/cut.json -o target/edit/karaoke.json --ops -
```

Words group into cues at sentence ends, at pauses of 400 ms and near nine words. The highlight uses the track above, so leave that one free.

## Place and size

- `--size` defaults to 54. Text never gets cut off: a cue that cannot fit two lines is an error. Shorten it or use a smaller size.
- `--rect X Y W H` sets the box in even pixels. For 1080×1920, start with `--rect 90 1240 900 240 --size 64`. It keeps clear of the buttons most apps draw at the bottom and right.
- The caption track must be higher than every picture track and free for the whole cut.

## Fix them later

- One typo: `{"op":"patch","media":"cc.s0002.text","props":{"text":"Second caption"}}`. IDs are `PREFIX.sNNNN` by SRT number, or `PREFIX.wNNNN` by first word.
- A new transcript: run the same command with `--update`, and the same prefix, track, rect and color.
- **Caption last.** Captions sit at fixed timeline frames. If you trim footage under them, plan them again from re-timed words.
- Captions that run past the end are an error. Add `--clip-to-cut` to drop them.

## Check

Look at the longest cue, a two-line cue and one over the brightest shot. White text on a bright picture needs help: patch a drop shadow or outline onto the caption clips.

```sh
./target/project apply target/edit/captioned.json -o target/edit/captioned2.json --ops '[
  {"op":"set","id":"cc.s0001","fields":{"effects":[{"type":"drop_shadow","radius":0,"dx":0,"dy":0,"spread":3,"tint":[0,0,0,1]}]}}]'
```
