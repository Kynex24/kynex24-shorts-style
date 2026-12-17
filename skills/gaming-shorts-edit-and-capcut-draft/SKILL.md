---
name: Gaming Shorts edit and CapCut draft
description: >-
  Use when cutting a vertical gaming YouTube Short/TikTok/Reel from a gameplay
  recording, or when building an editable CapCut desktop project (draft) for the
  user instead of only a rendered file.
---
# Gaming Shorts edit and CapCut draft

Cut a vertical gaming Short from a source recording, deliver it for review, and optionally hand it over as an editable CapCut desktop project.

## 0. Before starting
- Source footage comes from the user's PC Videos folder, including its recorder subfolders, such as Filmora, NVIDIA and Opptak. Never modify or move the originals.
- Check whether a finished or in-progress edit of the same recording already exists in the shared work folders (e.g. /workspace/shorts/<name>/). Reuse its cuts, sound effects and verified hit times instead of redoing the work.
- Timebox analysis. Find moments, build, QA, then export. Don't loop on re-inspecting frames once each hit time is pinned.
- Save usage: prefer connectors and file reads over browser automation, reuse lookups, and batch updates into one message. No progress pings, only report on completion or a real blocker.

## 1. Rules (check every edit against these)
- Vertical 1080x1920. Default length 30 s, longer only when the user asks.
- Captions at the bottom, clean, no watermark, no emojis, gameplay stays visible. Time them to the spoken words and the emotion in the voice.
- ONE version only: a single 1080x1920 file (the YouTube Shorts version), posted as-is on TikTok and Instagram Reels too. No separate per-platform files and no master copy.
- Title uses a number plus a precise percentage. The hook goes pain point, then promise, then roadmap. Titles, captions and descriptions are in English for a global audience.
- Thumbnail from a strong gameplay frame.
- Audio is royalty-free only: self-made, CC0 or public domain. Never popular songs or anything registered in YouTube Content ID.
- Don't use auto-caption or clip tools that add watermarks or emoji captions, such as OpusClip or Submagic captions, and don't use Higgsfield.
- Never use practice voice takes unless the user approves them.
- Always post the finished file in the chat for review first. Never publish, schedule, upload, or post comment replies or likes without the user's explicit yes for that specific item.

## 2. Find the moments
1. Get a transcript of the recording's voice with word-level timestamps.
2. Sample the video at 1 fps and score each second by visual difference from the previous frame plus audio peaks. Where the score spikes past a threshold, pull a denser cluster of frames (about 12 fps) around it to inspect the moment: kills, ability fires, big reactions, the ending.
3. Pick the hook moment, the payoff, and the ending or death moment.
4. For every sound-effect moment, pin the IMPACT frame (when the shot or ability hits the enemy: hit flash or damage number appearing), not the cast frame. Confirm it visually at full frame rate (30 fps strip) and record it in a list with source time and output time.

## 3. Build the timeline (approved style)
- Opening: punch-in on the strongest moment. Optionally a 2 s before-and-after flash, the board before the payoff and then right after it, with a hard cut and a boom.
- Board build at about 2x, fights at about 1.25x. Key hits and reactions at normal or slow speed. Keep the audio in sync through every speed change.
- Flash-zoom freeze on the big hits, with the biggest zoom saved for the payoff.
- Sound effects: the boom's PEAK must land on the impact frame (within 1 frame), not after it. Measure each sound file's lead-in (time from file start to its loudest point) and place it at impact time minus that lead-in. Map source times to output times through the speed ramps.
- Ending: let the final fight play out wide with no slow zoom. Put the boom on the final killing shot, then zoom into the player's avatar (little legend) for the ending, then the ending sting and fade.
- Music stays low, self-made, and ducked under voice.

## 4. QA before delivering
The bar is "the best edit possible with no mistakes."
- Check that each sound-effect peak lands within 1 frame of its impact frame: detect the peaks in the exported audio and compare them to the impact list. Note any hit time that was inferred rather than seen.
- Check the game audio is intact after mixing (no variable mix-ups replacing it with a tone).
- Check for caption typos and mistimed words, black or frozen frames, audio pops at cuts, clipping (true peak under -1 dBFS), a clean ending, and correct length and size.
- Fix anything wrong before you deliver it.

## 5. Editable CapCut project (optional)
CapCut desktop on Windows keeps projects at `%LOCALAPPDATA%\CapCut\User Data\Projects\com.lveditor.draft\<project name>\`, with the timeline in a plain-JSON `draft_content.json`.
Only create NEW projects. Never open, edit or overwrite the user's existing projects.
1. Make sure CapCut is closed.
2. Copy an existing project folder as a template under a new name, and work only in the copy.
3. Write `draft_content.json`: canvas 1080x1920, a video track with the cut segments (source file by absolute path, source in and out, timeline start, and speed), an audio track for the sound effects and music, and a text track for the captions. Update the name and id in `draft_meta_info.json`.
4. Keep a backup. If the format version looks encrypted rather than plain JSON, stop and fall back to rendered files.
5. Tell the user to open CapCut. The project shows in Local projects, ready to tweak.

## 6. Upload package
One title, description, tags and thumbnail, delivered in the chat with the file for review. The same file and text work for YouTube, TikTok and Instagram.
