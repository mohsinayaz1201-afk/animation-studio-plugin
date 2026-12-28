---
name: animation-studio
description: Use when the user asks Claude to make an animated story or video. Plans scenes, builds animation with real motion, and assembles the final clip.
---

# Animation studio

## Rules

- Animated stories must use real animation and motion: moving characters, objects, camera and transitions. Do not deliver static images with only a slow zoom or pan.
- Before building, confirm the story beats, scene list and target length with the user, unless they have already given them.
- Use the user's **voice-cleanup** skill on any voice track before it is placed in a scene. TODO: attach the skill file and add its steps here.
- Use the user's **ricks-clips** skill to cut and assemble the final clips. TODO: attach the skill file and add its steps here.
- If either skill file is missing from the chat, ask the user for it before starting that step.

## Workflow

1. **Plan:** write a scene list with, for each scene, the action, the motion, the duration and the voice line.
2. **Clean audio:** run voice-cleanup on each voice track.
3. **Animate:** build each scene with motion. TODO: choose the render method (code-based scenes, or an external tool) and document it here.
4. **Assemble:** run ricks-clips to cut and join the scenes.
5. **Check:** watch or review the output against the scene list. Confirm that every scene has motion and that audio is in sync.
6. **Deliver:** give the user the final file and a one-line summary.
