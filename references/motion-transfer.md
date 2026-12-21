# Motion Transfer for Reels

Motion transfer takes a **character still** and a **driving video**, and makes
the character perform the movement in the video. Use it when the user wants a
mascot, avatar, or illustrated character to dance, gesture, or act out a trend
as a Reel or Story.

This is an instructions-only workflow. The bundle ships no video client and
needs no extra key: use a motion transfer tool already connected to the agent,
or walk the user through doing it in the app they choose.

## Contents

- When this runs
- Inputs to collect
- Check the inputs first
- Path A: a connected tool
- Path B: manual
- Check the result
- Publish
- Hard rules
- When it goes wrong

## When this runs

- "Make my character do this dance", "copy the movement from this clip",
  "animate my mascot like this video", "motion transfer".
- Not for animating a still from a text prompt alone (plain image-to-video), and
  not for swapping an object or outfit inside an existing video.

## Inputs to collect

| Input | Required | Notes |
|---|---|---|
| Character still | yes | local file or hosted URL |
| Driving video | yes | local file or hosted URL; the clip whose movement is copied |
| Background source | ask if unclear | keep the still's background (default) or the video's |
| Surface | default Reel | Reel or Story, both 9:16 |

If the user has no character still, offer `lib.illustrate(prompt, kind="story")`
for a 9:16 one and get it approved before going on.

## Check the inputs first

A generation usually costs money, so catch a bad input before it runs. These are
working guidelines; the chosen tool's own limits win.

**Character still**
- One character, limbs visible and not cropped or crossed over the body.
- Framing matches the driving video: full body for a dance, waist-up for
  gestures. A headshot cannot drive legs it does not show.
- 9:16, with space around the body for the widest movement.

**Driving video**
- One performer, in frame the whole time, one continuous shot with no cuts.
- Steady camera, unless the user wants the camera movement copied too.
- Trimmed to the part that matters. For a local file:
  `ffmpeg -ss 2 -i driving.mp4 -t 8 -c:v libx264 -pix_fmt yuv420p driving-trim.mp4`
  (starts at 2s, keeps 8s).

If an input fails a check, say which one and how to fix it. Go on only if the
user accepts the risk.

## Path A: a connected tool

1. **Find the tool.** Look through the agent's available tools for motion
   transfer; it may be called motion control, recast, character animation, or
   puppeteering. It must accept an image **and** a driving video. A plain
   image-to-video tool does not qualify: it would invent the movement.
2. **Read its schema.** Take the parameter names, length cap, and resolutions
   from the tool itself. Do not guess them.
3. **Quote and confirm.** Show the tool, clip length, resolution, and cost (or
   say the tool gives no price). Wait for a yes. Start at the lowest useful
   resolution.
4. **Upload both files and generate once.** If the call times out, check the
   job's status before retrying, so the user is not charged twice.
5. **Save the result.** Download the MP4 locally; hosted result links can expire.

If more than one tool fits, recommend one and say why in a line. If none does,
use Path B.

## Path B: manual

Never block on a missing tool. Give the user this block with the brackets filled
in, then wait for the finished file:

```
Motion transfer brief
1. Open a video tool with motion transfer (also called motion control).
2. Character image: [file]
3. Motion / driving video: [file], trimmed to [start]-[end]
4. Background from: [image | video]
5. Format: 9:16, 1080p for the final
6. Export as MP4 and send me the file path
```

## Check the result

Watch the clip, or pull frames
(`ffmpeg -i result.mp4 -vf fps=2 frame-%03d.png`) and look at them:

- The character stays the same person or design from first frame to last.
- Hands, feet, and face hold up at the fastest moment.
- The movement matches the driving video, with no frozen or skipped section.
- The first second already moves; trim a static lead-in.
- It is 9:16, MP4 or MOV, and inside the limits in `media-workflow.md`.

Report what is wrong plainly. Do not rerun a paid generation without a new yes.

## Publish

Write the caption with `ig-caption-writer`, get approval on the caption **and**
the clip, then pass the local file:

```python
from lib import publish

publish(
    "reel",                     # or "story"
    draft_text="<approved caption>",
    target_url="https://www.instagram.com/",
    media=["result.mp4"],
)
```

Without a Publora key this returns the copy-paste caption block, as usual.

Remind the user to turn on Instagram's AI label when the clip looks realistic.
It is set in the Instagram app; `publish()` does not set it.

## Hard rules

- **Consent for real people.** If the still shows a real, identifiable person,
  they must be the user or have agreed to this use. Decline public figures,
  sexualized or degrading results, and anything meant to pass as real footage.
- **Rights to the driving video.** Use the user's own clip or one they have
  permission to use. When the movement is someone's signature choreography,
  suggest crediting them in the caption.
- **Audio is separate.** Do not carry over the driving video's soundtrack by
  default. Add licensed or Instagram library audio in the app.
- **No generation without a yes on cost, no publish without a yes on the clip.**

## When it goes wrong

| Problem | Likely cause | Fix |
|---|---|---|
| Limbs warp or merge | arms crossed or cropped in the still | use a still with a clear, open pose |
| Legs or hips look invented | still framed tighter than the video | match the framing, or crop the video |
| Character changes mid-clip | a cut or a turn away from camera | trim to one continuous, front-facing shot |
| Character slides around | moving camera in the driving video | use a locked-off clip |
| Wrong background | background source left at the tool's default | set it explicitly to image or video |
| Result is cut short | clip is over the tool's length cap | trim it, or split it and join the parts |
