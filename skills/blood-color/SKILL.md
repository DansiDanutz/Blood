---
name: blood-color
description: Correct and grade video color in Blood. Use for exposure, white balance, contrast, saturation, reading scopes, matching two shots, changing one color, applying a .cube LUT, and checking for clipping.
---

# Color

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md). Work in this order: correct each shot, match the shots, then put one look over everything.

## 1. Measure

```sh
./target/project scopes target/edit/cut.json --at f90
./target/project scopes target/edit/cut.json --at f90 --roi 500 260 200 160
```

Values are 0 to 255.

| Field | Read it as |
|---|---|
| `y.p01`, `y.p50`, `y.p99` | Blacks, middle, whites |
| `clip.any_high`, `clip.any_low` | Share of pixels that lost detail |
| `tint` | Red minus green, blue minus green. On a grey object both should be near 0. |
| `contrast.p90_p10` | Spread |

## 2. Correct one shot

```sh
./target/project apply target/edit/cut.json -o target/edit/graded.json --ops '[
  {"op":"set","id":"clip1","fields":{"effects":[
    {"type":"grade","stops":0.3,"kelvin":5900,"tint":0.02,"contrast":1.08,"saturation":1.05}]}}]'
./target/project still target/edit/graded.json --at f90 -o target/edit/graded.png
```

`stops` above 0 brightens. `kelvin` below 6500 cools, above warms. Positive `tint` adds magenta. Measure again: a grade that raises `clip.any_high` costs detail. Setting `effects` replaces the list, so include effects already there, or `patch` one value: `"effects[0].stops": 0.2`.

## 3. Match two shots

`--reference` is a **project file**, not a clip. It can be the same project. Compare patches of the same subject, and keep one pair back as a check:

```sh
./target/project match target/edit/cut.json --reference target/edit/cut.json --clip clip2 --pairs '[
  {"reference":{"at":48,"roi":[80,60,240,200]},"target":{"at":396,"roi":[110,80,300,240]}},
  {"reference":{"at":90,"roi":[80,60,240,200]},"target":{"at":430,"roi":[110,80,300,240]},"holdout":true}]'
```

Add a `neutral` patch of something grey to every pair to balance white as well. It refuses clipped patches and large differences, and says why in `reasons`. When it does, grade by hand using `scopes` on the same patches. When it proposes a grade, `--emit-ops` gives the ops to apply.

## 4. Change one color

```sh
./target/project qualify target/edit/cut.json --clip clip2 --at 400 --sample 100 100 60 60 --emit-ops \
  | ./target/project apply target/edit/cut.json -o target/edit/red.json --ops -
```

This adds a neutral `hsl_secondary`. Patch `hue`, `saturation` or `stops` on it. Set `"matte":true` to see what is selected, and check other frames, because light changes the selection. Skin, orange and wood sit close together.

## 5. Look, with a LUT

```sh
./target/project apply target/edit/cut.json -o target/edit/lut.json --ops '[
  {"op":"media","id":"film","path":"look.cube"},
  {"op":"set","id":"clip1","fields":{"effects":[{"type":"lut","src":"film","space":"srgb","strength":0.7}]}}]'
```

It takes 3D `.cube` files up to 65 samples per side. The table must expect normal display video. It will not convert camera log. To cover the whole cut, put the effect on an adjustment layer: see [blood-transitions](../blood-transitions/SKILL.md).

## Judge it

Put stills of neighboring shots side by side. Look at skin, then blacks, then the brightest point. Compare at the cut, since that is where a mismatch shows. For film stocks and rendered scenes, read [the grade guide](../bloodshot/references/grade.md).
