---
name: blood-speed
description: Change the speed of footage in Blood. Use for slow motion, fast motion, speed ramps, freeze frames, reverse playback, and keeping an action on a beat while the speed changes.
---

# Change speed

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md). Speeds are strings: `"1/2"`, `"2"`, `"-1"`. The range is 1/16 to 16.

**How much source does it use?** A clip shows `duration × speed` source frames. At `"1/2"`, 120 frames on the timeline use 60 from the source.

## Steady

```sh
./target/project apply target/edit/cut.json -o target/edit/slow.json --ops '[
  {"op":"set","id":"clip1","fields":{"speed":"1/2","duration":300}}]'
```

Blood repeats frames; it does not invent new ones. Slow motion looks smooth only when the source has spare frames. A 120 fps source in a 60 fps project holds up at `"1/2"`, and a 30 fps source steps.

## Freeze a moment

Split at the frame, then hold it. `in` is the source frame to hold.

```sh
./target/project apply target/edit/cut.json -o target/edit/freeze.json --ops '[
  {"op":"split","id":"clip1","at":120,"new_id":"held"},
  {"op":"set","id":"held","fields":{"in":119,"duration":180,"speed":"0","audio":false}}]'
```

## Reverse

`in` is the **last** source frame, because playback starts there. Reverse and freeze need `"audio":false`.

```sh
./target/project apply target/edit/cut.json -o target/edit/reverse.json --ops '[
  {"op":"set","id":"clip1","fields":{"in":299,"duration":300,"speed":"-1","audio":false}}]'
```

## Ramp

Fast in, slow through the hit, fast out:

```sh
./target/project apply target/edit/cut.json -o target/edit/ramp.json --ops '[
  {"op":"set","id":"clip1","fields":{"audio":false,"ramp":{"keys":[
    {"at":0,"speed":"1"},{"at":60,"speed":"1/4"},{"at":150,"speed":"1/4"},{"at":200,"speed":"1"},{"at":300,"speed":"1"}]}}}]'
./target/project inspect target/edit/ramp.json --at f150 --compact
```

- Keys are timeline frames from the clip start. The first is 0. The last must reach the end of the clip.
- Speed changes in a straight line between keys. `"hold":true` keeps it flat until the next key.
- Do not set `speed` on a clip that has a `ramp`.
- The source must have a constant frame rate equal to the project's.
- To have pitch follow the speed, use `"audio":true` on the clip and `"sound":"varispeed"` inside `ramp`. Otherwise put the sound on its own clip.

## Land the action on a frame

Between two keys the clip uses `(speed a + speed b) / 2 × frames` of source. In the ramp above, frames 0 to 60 use 37.5. Frames 60 to 150 use 22.5. So timeline frame 150 shows source frame 60.

Work out which source frame holds the hit, adjust `in` or a key, then confirm `source_frame` with `inspect --at`. Look at stills one frame either side.

## Check

- The schema marks freeze, reverse and ramps as Metal only. In `0.1.0` they also rendered on Linux with Vulkan. Test a short range first on your machine.
- Watch the ramp at full speed. Stills cannot show a jerk.
- Look at the last frame. A curve that needs more source than exists is refused.
- Render a second on each side of the change, not just the change.
