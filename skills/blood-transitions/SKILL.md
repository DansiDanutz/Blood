---
name: blood-transitions
description: Join shots and add visual effects in Blood. Use for crossfades, push transitions, fades to black, blur, glow, film grain, masks, green screen keying, blend modes, mattes and adjustment layers.
---

# Transitions and effects

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md). A straight cut is usually right. Use a dissolve when time or place changes, and a push when the direction means something.

## Dissolve or push

Both shots need spare frames past the cut. A 15 + 15 frame dissolve needs 15 unused frames at the end of the left source and 15 before the `in` of the right one.

```sh
./target/project apply target/edit/cut.json -o target/edit/dissolve.json --ops '[
  {"op":"trim","id":"clip1","start":0,"end":270,"ripple":true},
  {"op":"set","id":"clip2","fields":{"in":30,"duration":240}},
  {"op":"transition","left":"clip1","right":"clip2","before":15,"after":15}]'
./target/project still target/edit/dissolve.json --at f270 -o target/edit/dissolve.png
```

For a push, add `"kind":"push","direction":"left"`. Sound crossfades with the picture when both clips have it. The pair must be plain clips: add effects or transforms on an adjustment layer above, not on the clips themselves.

`transition` moves one clip to the next track to make the overlap. Check `inspect --compact` before adding more there.

## Fades

`fade_in` and `fade_out` change **only the sound**. The picture needs opacity keys. This fades both up from black:

```sh
./target/project apply target/edit/cut.json -o target/edit/fade.json --ops '[
  {"op":"set","id":"clip1","fields":{"fade_in":30,"transform":{"opacity":[{"at":0,"value":0},{"at":30,"value":1}]}}}]'
```

The picture fades from whatever is underneath, which is black at the bottom. Key times count from the start of the clip, so a fade out ends on the clip's `duration`.

## Effects

Effects are a list on the clip and run in order. Setting `effects` replaces the whole list.

| Look | Effect |
|---|---|
| Soft background | `{"type":"blur","radius":24}` |
| Glow on bright areas | `{"type":"glow","radius":64,"intensity":1.5}` |
| Film grain | `{"type":"film_grain","amount":0.8,"size":1.3,"seed":42}` |
| Oval spotlight | `{"type":"mask","shape":"ellipse","center_x":640,"center_y":360,"half_width":300,"half_height":240,"feather":60}` |
| Whip blur | `{"type":"directional_blur","length":[{"at":0,"value":120},{"at":8,"value":0}],"angle":0}` |

Most numbers also take keyframes: `[{"at":0,"value":8},{"at":10,"value":0}]`. `./target/project schema --section effects` has every control and its limits.

## One effect over everything

An adjustment layer changes all tracks below it:

```sh
./target/project apply target/edit/cut.json -o target/edit/look.json --ops '[
  {"op":"generate","id":"look","source":{"type":"adjustment"}},
  {"op":"add","clip":{"id":"look1","src":"look","track":8,"at":0,"in":0,"duration":600,
    "effects":[{"type":"grade","contrast":1.08},{"type":"film_grain","amount":0.6,"seed":7}]}}]'
```

It accepts `grade`, `hsl_secondary`, `invert`, `lut`, `blur`, `film_grain` and `luma_key`.

## Green screen

Put the keyed shot above its background. Clean the edge, then let the background light wrap around it.

```sh
./target/project apply target/edit/cut.json -o target/edit/key.json --ops '[
  {"op":"set","id":"clip2","fields":{"track":1,"at":0,"effects":[
    {"type":"chroma_key","screen":[0,1,0],"spill":0.6},
    {"type":"matte_cleanup","choke":1,"feather":1.5},
    {"type":"light_wrap","strength":0.6,"radius":24}]}}]'
```

`screen` is in linear light. Real screens are not pure green, so sample the color and convert it. Set `"matte":true` on `chroma_key` to see the cutout alone. Check hair, motion blur and any green in the clothes.

## Blend modes

Set `"blend"` on a clip: `screen` for flares and light leaks on black, `multiply` for shadows and paper, `soft_light` for texture.

## Flashes

Do not flash the frame more than twice a second. Run the picture check in [blood-delivery](../blood-delivery/SKILL.md) on anything that strobes.
