---
name: blood-movie
description: Make a whole movie or episode with Blood, from idea to finished file. Use for planning scenes and shots, mixing recorded footage with generated animation, building an intro or explainer, assembling scenes, and reviewing a full film.
---

# Make a movie

Two tools do the work. A **film** is Blood code that draws every frame: titles, diagrams, 3D, simulated sound. A **project** is a JSON cut that joins films, footage, voice and music. Most movies use both.

## 1. Agree on the brief

Ask only for what is missing: who watches it, how long, which shape (16:9 or 9:16), the frame rate, and what footage, voice and music exist. Run `probe` on every file. Then write one sentence for what the viewer should feel or know at the end.

## 2. Write the shot list

| # | Time | Picture | Sound | Made with |
|---|---|---|---|---|
| 1 | 0:00–0:02.5 | Two circles touch, a lamp lights | Tick at contact | Film |
| 2 | 0:02.5–0:07.5 | Hands assemble the lamp | Voice, line 1 | Footage |

Give each shot one job. Open with the strongest picture or question. Time the spoken words first: about 150 per minute. The voice sets the length, and pictures fit to it.

Turn that list into a movie you can already watch, with grey cards where shots are missing, using the storyboard in [blood-first-cut](../blood-first-cut/SKILL.md#build-from-a-storyboard).

Record a rough voice on a phone before anything is polished. It gets the timing right, and a better take can replace it later. Ask before using a computer voice.

## 3. Draw the generated shots

Start from a film that works. This copies one, checks it, and looks at two frames before rendering:

```sh
sed 's/copper_relay/my_opening/g; s/copper-relay/my-opening/g; s/Copper Relay/My Opening/g' \
  skills/bloodshot/examples/copper_relay.blood > src/examples/flagship/my_opening.blood
./scripts/bloodshot verify my_opening
./target/my_opening --stills target/edit/open --at f30,f90 --json
./scripts/bloodshot render my_opening target/edit/opening.mp4
```

A film run with `--audio-out` writes only the WAV. Render the picture with its own command.

Reach `CLEAN`, then change the words, colors and timing in your copy. The [first-film lesson](../bloodshot/references/first-film.md) explains this film line by line, and `./scripts/bloodshot catalog "<what you need>"` finds ready parts. For [acting](../bloodshot/references/acting.md), [cameras](../bloodshot/references/camera.md), [lighting](../bloodshot/references/lighting.md) and [sound design](../bloodshot/references/sound.md), read the filmmaking guides.

### Look before a long render

```sh
BLOODSHOT_SPP=5 ./target/my_opening --size 960x540 --scale 1 --stills target/edit/sheet --at f0,f30,f60,f90,f120 --json
```

Take a still from every shot and look at them side by side. In one film this caught an overhead camera that had turned the subject upside down.

- Write `f90` for a frame. A bare `90` means milliseconds.
- Keep `--size 960x540 --scale 1` for small previews of a 2D film. A smaller size crops the layout instead of shrinking it.
- Make frame 0 a finished picture. It often becomes the thumbnail.

### Lessons from films made here

- **One table of beats.** Put the hits in their own file and let camera, picture and score all read it. Nothing needs syncing later.
- **Music endings.** Use `Score.bounce` for a finished track. `Score.bounce_raw` skips `tail_fade`, so the sound stops hard unless you fade it yourself and then master once.
- **Read both results.** In `verify --json`, look at `audio_qa.passed` as well as `clean`. The picture can pass while the sound fails.
- **Dark liquid.** Clear or red liquid looks black in a black set. Put something bright behind it, and try an `ior` nearer 1.16.
- **Glow.** Flat glowing surfaces look like plastic. Light seen through ribs or gaps looks like a machine. Keep green and blue emission low, or red turns salmon.
- **Small spaced letters.** If captions drawn with `Stage.type_line` space unevenly on Linux, shape them with `DisplayLine.shape`.

3D shots want a Mac with Apple Silicon. Preview at `BLOODSHOT_SPP=8` and a small `--size` before spending time on a full render.

## 4. Assemble a rough cut

```sh
./target/project init target/edit/opening.mp4 target/edit/a.mp4 target/edit/b.mp4 --rate 60 --size 1280x720 -o target/edit/movie1.json
./target/project inspect target/edit/movie1.json --compact
./target/project render target/edit/movie1.json --from 120 --to 210 -o target/edit/join.mp4
```

Watch the whole rough cut before you polish anything. Cut what does not earn its place.

## 5. Finish in this order

1. **Picture lock**: [cuts](../blood-video-edit/SKILL.md), [rhythm](../blood-beat-cuts/SKILL.md), [speed](../blood-speed/SKILL.md).
2. [Transitions and effects](../blood-transitions/SKILL.md), [tracking](../blood-tracking/SKILL.md).
3. [Color](../blood-color/SKILL.md).
4. [Titles](../blood-titles/SKILL.md).
5. [Sound](../blood-audio-mix/SKILL.md).
6. [Captions](../blood-captions/SKILL.md), last, because they sit at fixed times.
7. [Delivery](../blood-delivery/SKILL.md) in each shape.

For a long movie, keep each scene in its own project. `init` accepts `.json` projects as clips, so scenes can change separately. Scene sound is not included that way: render a scene to a file first if it carries sound.

## 6. Review

Check stills at the start, middle and end, and on both sides of every cut. Then watch the full film with sound, once without stopping. Report the file, its settings, what you checked, and what nobody has watched or heard yet.

To make a series, turn the finished project into a template with [blood-automate](../blood-automate/SKILL.md).
