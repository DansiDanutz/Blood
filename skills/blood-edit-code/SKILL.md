---
name: blood-edit-code
description: Edit timelines from Blood code instead of JSON. Use for generating many cuts from data, building an editing tool in Blood, exact frame math, undo history, or placing recorded video inside a Bloodshot film.
---

# Edit in code

Use the JSON editor in [blood-video-edit](../blood-video-edit/SKILL.md) for a normal cut. Use `bloodshot.edit` when a program decides the edit: hundreds of versions, cuts from data, or your own tool.

A `Sequence` is a value. Each edit returns a new one and leaves the old one alone. Time is whole frames, so nothing drifts.

```blood
namespace bloodshot.edit

priv fn two_shots() -> Sequence fails { Error } {
    let a = SourceId { raw: 0u32 }
    let b = SourceId { raw: 1u32 }
    // The list holds each source's length in frames. SourceId is an index into it.
    Sequence.new(Timebase.integer(60u32), [300, 240], [Track {
        kind: TrackKind.Video
        clips: [Clip.new(a, 0, 0, 120, Speed {})?, Clip.new(b, 120, 30, 150, Speed {})?]
    }])?
}

test "insert a cutaway, then take it back" {
    let video = bloodshot.TrackId { raw: 0u32 }
    let before = two_shots()?
    let cutaway = Clip.new(SourceId { raw: 1u32 }, 60, 200, 230, Speed {})?
    let after = before.insert(video, cutaway)?
    assert after.tracks()[0].clips.len() == 4
    let inverse = Inverse.between(before, after)?
    assert after.undo(inverse)? == before
}
```

`Clip.new(source, at, first, last, speed)` takes source frames `[first, last)`. From another namespace, write the full path: `bloodshot.edit.Clip.new`. To try the snippet, save it as `src/edit/example_tests.blood`, run `./scripts/bloodshot test --only src/edit/example_tests.blood`, and delete it afterwards.

## Operations

| Job | Call |
|---|---|
| Open space and add | `insert(track, clip)` |
| Replace what is there | `overwrite(track, clip)` |
| Remove, keep or close the gap | `lift(track, first, last)`, `ripple_delete(track, first, last)` |
| Cut in two | `split(track, at)` |
| Move an edge | `trim_in` and `trim_out` with `Trim.Ripple` or `Trim.Roll` |
| Same slot, other footage | `slip(track, clip, frames)` |
| Move between neighbors, or anywhere | `slide(track, clip, delta)`, `move_clip(track, clip, to, at)` |
| Speed | `retime(track, clip, Retime { .. })`, `SpeedRamp.compile(clip, keys)` |

- **Clip numbers belong to one version.** After an insert, `ClipId 1` may be another clip. Look it up again.
- Errors say how much is missing: `Issue.InHandle { missing, scale }` means the source is `missing / scale` frames short.
- `Timebase { num: 60000, den: 1001 }` is 59.94 fps. Convert to time with `base.ns(frame)`, never by adding up a rounded frame length.
- For a ramp, check `source_at` at both ends of the clip.

The contracts are in the `///` headers of [sequence](../../src/edit/sequence.blood), [ops](../../src/edit/ops.blood), [ramp](../../src/edit/ramp.blood) and [retime](../../src/edit/retime.blood).

## Recorded video inside a film

[VideoSource](../../src/host/io/video_plate.blood) opens a file for a film. Keep the source alive for the whole run. `oriented_plate` shows phone video upright. See [footage](../bloodshot/references/footage.md) for tracking and compositing it.

## From data to finished cut

A simple route is to write the edit list as JSON ops and let the editor apply them. Every rule is checked for you, and the result renders on every platform:

1. Build a list of ops in your program. `./target/project schema --section ops --pretty` has the shapes.
2. Run `./target/project apply cut.json --ops ops.json --dry-run`.
3. Apply with `-o`, then check stills as usual.
