---
name: blood-first-cut
description: Turn raw footage into a first cut automatically with Blood. Use for removing pauses, silence or filler words from a talking video, cutting several clips to a song, making a highlight montage, or building a video from a storyboard of scenes.
---

# From footage to a first cut

`autocut` writes an ordinary project file. Every cut it makes can be changed afterwards with [blood-video-edit](../blood-video-edit/SKILL.md). It does the sorting. You still do the judging.

Check the [color tags](../blood-video-edit/SKILL.md#check-the-color-tags-first) of the footage first.

## Remove the pauses from someone talking

```sh
./scripts/bloodshot autocut pauses target/edit/talk.mp4 -o target/edit/tight.json
```

It prints how much shorter the video got and in how many pieces. Pass several files to join them in order.

| It sounds | Change |
|---|---|
| Rushed, breathless | `--pad-ms 200`, or `--min-pause-ms 800` |
| Still slow | `--min-pause-ms 350` |
| Words clipped, or soft endings missing | `--silence-dbfs -50`, `--pad-ms 200`. Start here for a quiet speaker. |
| Nothing was cut | The room is noisy. Try `--silence-dbfs -32`. |

With a transcript, `[{"text","start","end"}]` under `"words"` in seconds, it also removes filler words and moves the transcript onto the new timeline:

```sh
./scripts/bloodshot autocut pauses target/edit/talk.mp4 -o target/edit/clean.json \
  --words target/edit/talk.words.json --drop um,uh --words-out target/edit/clean.words.json
./target/project captions target/edit/clean.json --input target/edit/clean.words.json --prefix kw --track 40 --emit-ops \
  | ./target/project apply target/edit/clean.json -o target/edit/captioned.json --ops -
```

Do not drop words that carry meaning, such as "like" or "so", without reading each one. Removing words can change what a person said. Check that the meaning holds.

Each join is a jump cut. Cover the worst ones with another shot on track 1, or alternate a small zoom: `"transform":{"scale_x":1.08,"scale_y":1.08}` on every second piece.

## Cut clips to a song

```sh
./scripts/bloodshot autocut montage target/edit/a.mp4 target/edit/b.mp4 target/edit/talk.mp4 \
  --music target/edit/music.wav --seconds 8 --min-shot 0.8 --max-shot 3 -o target/edit/montage.json
```

It cuts on the strongest beats in reach, takes the clips in the order given and shows a new part of a clip each time. It does not know which moment is good. Look at each shot, and use `slip` to bring the best action onto the beat without moving a cut. It handles up to 300 seconds of a song.

## Build from a storyboard

Write the scenes. Paths are relative to this file:

```json
{
  "size": "1280x720", "rate": "30", "music": "music.wav",
  "scenes": [
    {"card": "The lamp that listens", "seconds": 2},
    {"clip": "talk.mp4", "from": 1, "seconds": 3, "title": "Bench test, day one"},
    {"image": "photo.png", "voice": "line1.wav"},
    {"todo": "Hands press the switch", "seconds": 2}
  ]
}
```

```sh
./scripts/bloodshot autocut story target/edit/story.json -o target/edit/movie.json
./target/project render target/edit/movie.json -o target/edit/movie.mp4
```

- Each scene has one picture: `clip`, `image`, `card` (words on a plain background) or `todo` (a grey card for a shot you do not have yet).
- A `voice` file sets the length of its scene. `seconds` is then only a minimum. The music dips under it.
- `title` puts words over a clip or image. Text shrinks to fit its box.
- A clip keeps its own sound unless it has a voice or `"mute": true`.
- For the whole story: `music_db` (−14), `duck_db` (12), and `background` (a color).

Replace a `todo` with a `clip` when the shot arrives, and run it again with `--replace`. That overwrites edits made by hand to the project, so finish the storyboard first, then polish.

## Then look at it

Render the first cut and watch all of it with sound before changing anything. Continue in the order given in [blood-movie](../blood-movie/SKILL.md#5-finish-in-this-order).
