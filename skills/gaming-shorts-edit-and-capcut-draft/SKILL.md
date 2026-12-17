---
name: Gaming Shorts edit and CapCut draft
description: >-
  Use when cutting a vertical gaming YouTube Short/TikTok/Reel from a gameplay
  recording, or when building an editable CapCut desktop project (draft) for the
  user instead of only a rendered file.
---
# Gaming Shorts edit and CapCut draft

Cut a vertical gaming Short from a source recording, deliver it for review, and optionally hand it over as an editable CapCut desktop project.

## 1. Rules (check every edit against these)
- Vertical 1080x1920. Default length 30 s, longer only when the user asks.
- Captions at the bottom, clean, no watermark, no emojis, gameplay stays visible. Time them to the spoken words and the emotion in the voice.
- Four versions from the same clip: YouTube Shorts, TikTok, Instagram Reels, and a master archive copy that is never posted.
- Title uses a number plus a precise percentage. The hook goes pain point, then promise, then roadmap.
- Thumbnail from a strong gameplay frame.
- Audio is royalty-free only: self-made, CC0 or public domain. Never popular songs or anything registered in YouTube Content ID.
- Always post the finished files for review first. Never publish, schedule or upload without the user's explicit yes for that item.

## 2. Find the moments
1. Get a transcript of the recording's voice with word-level timestamps.
2. Sample the video at 1 fps and score each second by visual difference from the previous frame plus audio peaks. Where the score spikes past a threshold, pull a denser cluster of frames (about 12 fps) around it to inspect the moment: kills, ability fires, big reactions, the ending.
3. Pick the hook moment, the payoff, and the ending or death moment.

## 3. Build the timeline
- Opening: punch-in on the strongest moment. Optionally a 2 s before-and-after flash, the board before the payoff and then right after it, with a hard cut and a boom.
- Board build at about 2x, fights at about 1.25x. Key hits and reactions at normal or slow speed. Keep the audio in sync through every speed change.
- Flash-zoom freeze on the big hits, with the biggest zoom saved for the payoff.
- Sound effects land on the exact frame of the action, such as a boom on an ability fire.
- Ending: let the final fight play out wide with no slow zoom. Put the boom on the final shot, then zoom into the player's avatar for the death or ending moment, then the ending sting and fade.
- Music stays low, self-made, and ducked under voice.

## 4. QA before delivering
Go frame by frame through the main version. Check that every sound effect lands within about 1 frame of its action and that nothing drifts in the sped-up sections. Check for caption typos and mistimed words, black or frozen frames, audio pops at cuts, a clean ending, and the correct length and size on all versions. Fix anything wrong before you deliver it.

## 5. Editable CapCut project (optional)
CapCut desktop on Windows keeps projects at `%LOCALAPPDATA%\CapCut\User Data\Projects\com.lveditor.draft\<project name>\`, with the timeline in a plain-JSON `draft_content.json`.
1. Make sure CapCut is closed.
2. Copy an existing project folder as a template under a new name. Never edit the user's existing projects.
3. Write `draft_content.json`: canvas 1080x1920, a video track with the cut segments (source file by absolute path, source in and out, timeline start, and speed), an audio track for the sound effects and music, and a text track for the captions. Update the name and id in `draft_meta_info.json`.
4. Keep a backup. If the format version looks encrypted rather than plain JSON, stop and fall back to rendered files.
5. Tell the user to open CapCut. The project shows in Local projects, ready to tweak.

## 6. Upload package
Title, description, tags, and a thumbnail for each platform, delivered with the files for review.
