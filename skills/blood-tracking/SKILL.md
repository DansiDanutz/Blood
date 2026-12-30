---
name: blood-tracking
description: Track, stabilize and composite footage in Blood. Use for pinning a logo or text to a moving object, screen replacement, smoothing shaky video, following a subject with the camera, removing an object or mark, and putting titles behind people.
---

# Track and composite

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md).

## Pin artwork to a surface

1. Choose a clear frame and a **textured, flat** patch that stays visible. Blank walls and shiny glass do not track.
2. Track it. Positions are pixels in the source file. `--to` is exclusive.
3. Attach the artwork to the track.

```sh
./scripts/bloodshot track --input target/edit/shot.mp4 --to 120 --reference 45 \
  --roi 500,250,280,220 --model homography --adaptive > target/edit/plane.json
./target/project init target/edit/shot.mp4 target/edit/logo.png --rate 60 --size 1280x720 --still-frames 120 -o target/edit/base.json
./target/project apply target/edit/base.json -o target/edit/pinned.json --ops '[
  {"op":"set","id":"clip2","fields":{"at":0,"track":1,"rect":[0,0,280,220],
   "pin":{"path":"plane.json","plate":"clip1","loss":"hide"}}}]'
```

Match the artwork's `rect` shape to the tracked patch. `plate` names the clip being tracked, so the pin still fits after trims and speed changes. If the flat area differs from the patch, such as a phone screen, give its corners with `pin.surface`.

Look at the reference frame, the fastest frame and the last frame:

```sh
./target/project still target/edit/pinned.json --at f45 -o target/edit/pin_ref.png
./target/project still target/edit/pinned.json --at f110 -o target/edit/pin_late.png
```

| Model | For |
|---|---|
| `translation`, `similarity` | A point or sticker; similarity adds turn and size |
| `homography` | A flat surface seen at an angle: signs, screens, walls |
| `surface` | Fabric. Patch at least 128 px. See [cloth](../../docs/cloth.md). |
| `cylinder` | Labels on bottles and cans |

**If it slides,** read the track first. Frames with `"status":"lost"` or low `confidence` point to the cause: something passes in front, blur, or no texture. Move the patch, change the reference frame, or split at the problem. Always track each shot separately.

## Follow a subject

```sh
./target/project follow target/edit/pinned.json --clip clip2 --zoom 2 --smooth 6 --emit-ops \
  | ./target/project apply target/edit/pinned.json -o target/edit/follow.json --ops -
```

More `--smooth` gives a calmer camera that lags more. A zoom of 2 halves the resolution, so start from larger footage when you can.

## Steady a shaky shot

```sh
./target/project stabilize target/edit/base.json --clip clip1 --roi 480,240,300,240 --holdout 860,420,200,200
```

Choose two still, textured landmarks. The second is only used to check the result. `"status":"abstain"` means it will not guess, and `reasons` says why. Try larger or more detailed patches. It suits small shakes: the crop is limited to 10%. Add `--emit-ops` and apply once it accepts.

## Remove a mark

```sh
./target/project clone target/edit/base.json --plate clip1 --track target/edit/plane.json \
  --box 600 330 50 40 --suggest --id cleanup --emit-ops \
  | ./target/project apply target/edit/base.json -o target/edit/clean.json --ops -
```

It covers the box with moving texture from nearby on the same surface. Run it without `--emit-ops` to compare up to three sources; lower `score` is better. It works for marks on a surface, not for people walking through. Only remove marks from footage you have the right to change.

## Put a title behind someone

`holdout` keys the subject by color, and `occlude` uses a seed patch on the foreground. Both need clear color separation. Read `schema --section holdout` first. For hair, or a subject the same color as the background, bring a matte made elsewhere and use `"matte":{"clip":"mask","mode":"luma"}` on the title.

## Before you call it done

Watch the shot at full speed, twice. Sliding of one or two pixels shows in motion and hides in stills. Match grain and blur to the footage: `film_grain` on the artwork, and `pin.picture_blur` with a project shutter.
