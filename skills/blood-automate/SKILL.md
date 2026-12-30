---
name: blood-automate
description: Automate video editing with Blood. Use for processing a whole folder of videos the same way, repeating a look or title on every episode, making several sizes at once, resuming a batch, or running edits on a schedule on a Mac.
---

# Automate video edits

Get one video right by hand first with [blood-video-edit](../blood-video-edit/SKILL.md). Then repeat it.

## A folder in, finished files out

```sh
skills/blood-automate/scripts/batch-edit target/edit/in target/edit/out --size 1920x1080 --size 1080x1920
```

For every `.mp4`, `.mov` and `.m4v`, [batch-edit](scripts/batch-edit):

1. Keeps the source frame rate and fills the frame at each size. Use `--rate 30` for phone video with a variable rate.
2. Applies your edits, if you pass `--ops`.
3. Adds captions when `NAME.srt` sits beside `NAME.mp4`.
4. Levels the sound to −16 LUFS, or `--target -14`. A video without sound stays silent.
5. Renders, checks for flashes and picture faults, and only then moves the file into the output folder.

Originals are never changed. One bad file does not stop the rest: it prints `FAIL` with the path of its log, and the command exits 1. Run the same command again to do only what is missing. If you change the look, use a new output folder or remove the old results.

The vertical size is cropped around the center. Look at each one, and fix the framing by hand where the subject leaves the frame.

A `note` line names a video with missing color tags. Its color can shift between exports. [Tag a copy](../blood-video-edit/SKILL.md#check-the-color-tags-first) and run it again.

## Your look, on every video

Save any list of edits as a file. The video is always `clip1`:

```json
[{"op":"patch","id":"clip1","props":{"effects":[{"type":"grade","contrast":1.08,"saturation":1.05}]}}]
```

```sh
skills/blood-automate/scripts/batch-edit target/edit/in target/edit/graded --size 1280x720 --ops target/edit/look.json
```

- Use **absolute paths** for a logo, LUT or music in this file. Each project is written to its own folder.
- Leave track 40 free. Captions go there.
- Edits run once per size. Positions are pixels, so a title placed for landscape needs its own file for vertical.
- A title longer than the video adds black at the end. Keep titles shorter than the shortest video.
- On Linux, a clip that was trimmed by copying the stream (`ffmpeg -c copy`) can fail with `cannot index local MOV or MP4 video` once it has effects. Encode it again first.

## Start from raw footage

[blood-first-cut](../blood-first-cut/SKILL.md) removes pauses, cuts to music or builds from a storyboard, and prints one line when it succeeds. Chain it in a script: `autocut`, then `loudness`, `render` and `qa`.

## Change words from data

Keep a finished episode as a template, and patch only what differs:

```sh
./target/project init target/edit/a.mp4 --rate 60 --size 1280x720 -o target/edit/template0.json
./target/project apply target/edit/template0.json -o target/edit/template.json --ops '[
  {"op":"generate","id":"headline","source":{"type":"text","text":"Title","size":90,"weight":"bold"}},
  {"op":"add","clip":{"id":"headline","src":"headline","track":4,"at":0,"in":0,"duration":120,"transform":{"opacity":[{"at":108,"value":1},{"at":120,"value":0}]}}}]'
./target/project apply target/edit/template.json -o target/edit/ep12.json --ops '[
  {"op":"patch","media":"headline","props":{"text":"Episode 12"}}]'
./target/project measure target/edit/ep12.json
```

New words can be too long. Stop the job unless `overflow` is 0, or size them with `fit-text`. Swap footage the same way, with a `media` op on `src1`.

## Run it on a schedule on a Mac

A `launchd` agent can watch a folder. Only set one up when the user asks, and show them the file first. Use `WatchPaths` for the input folder, absolute paths everywhere, and a `PATH` that includes Homebrew:

```xml
<key>ProgramArguments</key>
<array>
  <string>/Users/ME/blood/skills/blood-automate/scripts/batch-edit</string>
  <string>/Users/ME/Movies/In</string>
  <string>/Users/ME/Movies/Out</string>
</array>
<key>EnvironmentVariables</key>
<dict><key>PATH</key><string>/opt/homebrew/bin:/usr/bin:/bin</string></dict>
<key>WatchPaths</key><array><string>/Users/ME/Movies/In</string></array>
```

A watched folder fires while a large file is still copying. Copy to another folder on the same disk, then move the file in.

## What should stay human

Automate the repeatable part: size, look, captions, levels, checks. Someone still chooses the story, approves the first result of a new look, and presses publish. Do not upload or post from a batch unless the user asked for exactly that.
