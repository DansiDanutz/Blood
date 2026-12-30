---
name: blood-titles
description: Make titles and motion graphics for a video with Blood. Use for animated text, lower thirds, text reveals, fitting text to a box, SVG logos, shapes, particles, reusable title templates and video inside text.
---

# Titles and graphics

Needs the editor from [blood-video-edit](../blood-video-edit/SKILL.md). Titles are generated media: `generate` makes the source, `add` puts it on a track.

## Letters rising in

```sh
./target/project apply target/edit/cut.json -o target/edit/title.json --ops '[
  {"op":"generate","id":"t","source":{"type":"text","text":"Signal","size":140,"weight":"bold",
    "animator":{"ty":28,"opacity":0,"selector":{"shape":"ramp_up","end":0.45,
      "offset":[{"at":0,"value":-0.45},{"at":24,"value":1}]}}}},
  {"op":"add","clip":{"id":"title1","src":"t","track":4,"at":30,"in":0,"duration":120,"transform":{"opacity":[{"at":108,"value":1},{"at":120,"value":0}]}}}]'
./target/project still target/edit/title.json --at f48 -o target/edit/title_mid.png
./target/project still target/edit/title.json --at f80 -o target/edit/title_rest.png
```

`animator` says how a letter looks before it arrives. The moving `offset` sweeps letters into place. Set `"basis":"words"` in `selector` to move whole words.

Fade a title with `transform.opacity` keys, as above. `fade_in` and `fade_out` change only sound, so a title that uses them pops on.

## Check that it fits

A single line that is too wide is cut to an ellipsis without an error. Measure before you render:

```sh
./target/project measure target/edit/title.json
./target/project fit-text '{"source":{"type":"text","text":"BLOOD","size":380,"weight":"bold"},"box":[40,200,1200,320],"min_size":80,"max_lines":1}'
```

In `measure`, `overflow` must be 0. `fit-text` returns the largest size that fits and a matching `rect`. Use both.

## Lower third, as a reusable template

Build it as its own project, then place it wherever you need it. The canvas and rate must match the cut.

```sh
./target/project init --rate 60 --size 1280x720 -o target/edit/blank.json
./target/project apply target/edit/blank.json -o target/edit/lower_third.json --ops '[
  {"op":"generate","id":"bar","source":{"type":"solid","color":"#C8102E","radius":8}},
  {"op":"generate","id":"name","source":{"type":"text","text":"Name","size":48,"weight":"bold","align":"left"}},
  {"op":"add","clip":{"id":"bar","src":"bar","track":0,"at":0,"in":0,"duration":120,"rect":[80,560,420,90],
    "transform":{"opacity":[{"at":110,"value":1},{"at":120,"value":0}],"tx":[{"at":0,"value":-520,"ease":"bezier","bezier":[0.16,1,0.3,1]},{"at":24,"value":0}]}}},
  {"op":"add","clip":{"id":"name","src":"name","track":1,"at":8,"in":0,"duration":112,"rect":[104,560,380,90],"transform":{"opacity":[{"at":0,"value":0},{"at":10,"value":1},{"at":102,"value":1},{"at":112,"value":0}]}}}]'
./target/project place target/edit/cut.json --input target/edit/lower_third.json --prefix intro --at 24 --emit-ops \
  | ./target/project apply target/edit/cut.json -o target/edit/placed.json --ops -
```

Change the words for one use with `{"op":"patch","media":"intro.m.name","props":{"text":"Dana Reyes"}}`.

## Logo from an SVG

```sh
./target/project svg target/edit/cut.json --input target/edit/dot.svg --at f0 --duration 60 --track 6 --prefix logo --offset 60 60 --emit-ops \
  | ./target/project apply target/edit/cut.json -o target/edit/logo.json --ops -
```

It takes paths, circles, plain rects and groups with solid colors. Convert text to outlines, and remove CSS, masks and filters. If the drawing is larger than the canvas, add `--scale`. For anything else, use a PNG with transparency as an ordinary clip.

## Video inside text

```sh
./target/project apply target/edit/cut.json -o target/edit/inside.json --ops '[
  {"op":"generate","id":"t","source":{"type":"text","text":"BLOOD","size":338,"weight":"bold"}},
  {"op":"add","clip":{"id":"word","src":"t","track":4,"at":0,"in":0,"duration":300}},
  {"op":"set","id":"clip1","fields":{"matte":{"clip":"word","mode":"alpha"}}}]'
```

## Taste

- Ease arrivals with `"bezier":[0.16,1,0.3,1]`. Leave faster than you arrived. Avoid `smooth` on position; it looks sluggish.
- Hold text for `max(0.6, words / 3.5)` seconds after it is fully readable.
- Two typefaces at most. `./target/project fonts --search Inter` finds the exact installed name for `font`.
- Set `{"op":"shutter","degrees":180,"samples":8}` for motion blur on moving graphics.

`schema --section generators` covers gradients, paths that draw themselves and particles. For 3D or fully custom motion, write a film: see [bloodshot](../bloodshot/SKILL.md).
