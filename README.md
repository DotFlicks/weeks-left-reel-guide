# How I made the "Weeks Left" stick-figure reel with AI

One voice-over + one reference image → a fully animated vertical reel with subtitles, music and thumbnails.

**Tools:** free ChatGPT (for the look) + Claude (for the animation).
**Time:** about 30–60 minutes, mostly waiting while Claude renders.

> [!NOTE]
> You came from Instagram? Welcome 👋 Make one, post it, and tag me **@dot.flicks**, I want to see it.

---

## Free or Pro?

| | What you make |
|---|---|
| **Claude Free** (the default in this guide) | **1 reel**: one hook + the body. |
| **Claude Pro or higher** | **3 versions** of the same reel, each with a different hook, so you can test which hook wins. |

Everything below works for a single reel. Wherever the 3-version route changes something, you'll see a **⭐ Pro** note.

---

## Contents

1. [What you need](#what-you-need)
2. [Write your script](#1-write-your-script)
3. [Record the voice-over](#2-record-the-voice-over)
4. [Make the reference image with ChatGPT (free)](#3-make-the-reference-image-with-chatgpt-free)
5. [Pick background music](#4-pick-background-music)
6. [Give everything to Claude](#5-give-everything-to-claude)
7. [Make the choices Claude asks for](#6-make-the-choices-claude-asks-for)
8. [Give notes like a director](#7-give-notes-like-a-director)
9. [Post and test](#8-post-and-test)
10. [Prompt 1: reference image (ChatGPT)](#prompt-1-reference-image-chatgpt)
11. [Prompt 2: the video (Claude)](#prompt-2-the-video-claude)
12. [Troubleshooting](#troubleshooting)

---

## What you need

- A **Claude** account ([claude.ai](https://claude.ai)). The free plan works for one reel. Make sure **Code execution and file creation** is turned on in [Settings > Capabilities](https://claude.ai/settings/capabilities).
- A **ChatGPT** account ([chatgpt.com](https://chatgpt.com)). The free plan works.
- A **voice-over**: your own voice, or a free open-source AI voice:
  - **[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)**: the most natural-sounding, with voice cloning and voice design. Needs a strong NVIDIA GPU.
  - **[Kokoro](https://github.com/hexgrad/kokoro)**: tiny and fast, for less powerful GPUs. You can [try it in your browser](https://hf.co/spaces/hexgrad/Kokoro-TTS) first.

  > [!TIP]
  > Not technical? Let Claude set it up. Paste one of the links above into Claude and ask:
  > *"Set up Kokoro (or Qwen3-TTS) for me and turn my script into a WAV voice-over."*
  > Qwen3-TTS runs on your own computer's GPU, so use Claude Code or the Claude desktop app for that one.
- A **music track** you're allowed to use (royalty-free or licensed).

> [!IMPORTANT]
> Every file you upload to Claude has to be **under 30 MB**. Voice-overs are usually fine; for long music tracks, export as **MP3** (a full-length WAV is often too big).

---

## 1. Write your script

- Aim for **30–50 seconds** spoken (about 110–140 words).
- A structure that works:
  **hook → a surprising number or fact → "and it gets worse" → why → the twist ("here's the part nobody tells you") → what to do → a short punchy ending that calls back to the start.**
- **⭐ Pro:** write **3 different hooks** for the same body, so you can test which one wins.

**Or just let Claude write it.** Paste this into Claude and fill in your topic:

```text
Write a 30-50 second voice-over script (110-140 words) for an animated stick-figure Instagram Reel about [YOUR TOPIC].

Structure: hook -> a surprising number or fact -> "and it gets worse" -> why it happens -> a twist ("here's the part nobody tells you") -> what to do about it -> a short, punchy last line that calls back to the start.

Give me 1 hook (one line) and a body that follows it. Use short sentences and simple words that are easy to read aloud, and make every line easy to picture as a simple drawing. Only use facts and numbers you're confident are accurate.

Format it exactly like this:
Hook 1: [hook]
Body: [body]
```

> [!TIP]
> Claude's answer is already in the right format, so save it as `transcript.txt` and you're done with that part of Step 2.
> **⭐ Pro:** change "Give me 1 hook" to "Give me 3 different hooks that all work with the same body", and add `Hook 2:` and `Hook 3:` lines to the format.

<details>
<summary><b>Example: my "Weeks Left" script (I made the 3-hook version)</b></summary>

**Hook 1:** Ever counted how many weeks you have left?
**Hook 2:** You'll never guess how many weeks you actually get to live.
**Hook 3:** Nobody ever told you how few weeks you actually get.

**Body (same for all three):**
If you live to 90, you get about 4,000. If you're 25, you've already spent 1,300 of them. And it gets worse. Psychologists have found that time feels like it speeds up as you get older. Why? Your brain records new moments in detail, but blurs repeated weeks together. Same job. Same scroll. Same weekend. A whole year can collapse into one blur. But here's the part nobody tells you. That means you can slow time down. Every new place, new person, new risk, your brain writes it down, and your life actually feels longer. So stop waiting for someday. Someday isn't on the calendar. You don't have forever. You have this week.

</details>

---

## 2. Record the voice-over

- Record (or generate) the whole script, hook + body, as **one file**.
- Export as **WAV** (or high-quality MP3), e.g. `weeks_left.wav`.

Then make a **`transcript.txt`** with the correct words (skip this if Claude wrote your script, since you already have it). Claude uses it to fix anything the speech-to-text mishears:

```text
Hook 1: [your hook]
Body: [the rest of the script]
```

> [!IMPORTANT]
> **⭐ Pro: 3 versions**
> - Record the **body once**, and each hook separately (same rule if you're using Qwen3-TTS or Kokoro).
> - Make **one audio file per version**: hook + the **same** body recording. Join them in CapCut, Audacity or any editor, e.g. `weeks_left_1.wav`, `weeks_left_2.wav`, `weeks_left_3.wav`.
> - The body has to be the **identical recording** in every file. That's what lets Claude render it once and keep every version identical after the hook.
> - Add `Hook 2:` and `Hook 3:` lines to your `transcript.txt`.

---

## 3. Make the reference image with ChatGPT (free)

1. Go to [chatgpt.com](https://chatgpt.com). A free account works.
2. Copy **[Prompt 1](#prompt-1-reference-image-chatgpt)** below and paste in your script where it says to.
3. You want **one image** with a grid of about **15 small panels** (3 across, 5 down), one per beat of your script, in a single consistent style. Claude copies that look **and** uses the panels as the storyboard.
4. Not quite right? Ask in the **same chat** ("keep the style, make it a 3x5 grid, same character in every panel") instead of starting over.
5. Download it as a **PNG**.

> [!TIP]
> Free accounts only get a few images a day, so paste the full prompt before you hit generate.
> Any style works (stick figures, chalkboard, comic ink, paper cut-out), but simple, bold, flat styles animate best.

---

## 4. Pick background music

- Choose a track you have the rights to use, and export it as **MP3** (keeps it under the 30 MB upload limit).
- The prompt sets it to **17% volume**, starting instantly, trimmed to the video and **fading out over the last 2 seconds**. Change those numbers in the prompt if you like.

---

## 5. Give everything to Claude

1. Open [claude.ai](https://claude.ai) and start a **new chat**.
2. Upload your **voice-over**, **`transcript.txt`**, the **reference image** and the **music file**.
3. Copy **[Prompt 2](#prompt-2-the-video-claude)** below, paste it and send.
   **⭐ Pro:** upload all 3 voice-overs and paste the **Pro add-on** under Prompt 2.

> [!NOTE]
> Claude writes and runs real animation code for this, so give it time. If it stops partway, type **"continue"** in the same chat.
> **On the free plan,** save usage by telling Claude *"Don't wait for me, render everything right away"* and asking for 1 thumbnail instead of 4.

---

## 6. Make the choices Claude asks for

- **Subtitles:** Claude shows a sheet of styles. Pick a letter, or ask for variations ("variations of A with different fonts and highlight colours").
  **⭐ Pro:** each version can get its own subtitle style.
- **Characters:** check the character sheet, and make sure arms, legs and accessories look right.
- **Don't want to wait around?** Tell it: *"Render everything right away, don't wait for me."*

---

## 7. Give notes like a director

Point at anything off in plain words:

- *"The guitar player's arm bends weird."*
- *"Remove the hat on the guy cheering."*
- *"Make the thumbnail punchier, less flat."*

Claude fixes the shared files, so every shot updates.

**You get:** your MP4 (1080×1920, ready for Reels, TikTok and Shorts), thumbnails, and a one-line description.
**⭐ Pro:** one MP4 per hook, identical after the hook.

---

## 8. Post and test

- Post your reel and use the thumbnail Claude recommends as the cover.
- Want to test it first? Post it as an Instagram **Trial Reel** (shown to non-followers first).
- **⭐ Pro:** post each version as a Trial Reel, compare them after 24–48 hours, then share the winning hook to your main feed.
- Tag me **@dot.flicks** 🎉

---

## Prompt 1: reference image (ChatGPT)

Paste into ChatGPT (the free plan is fine), with your script at the bottom:

```text
Create ONE image: a storyboard sheet with 15 panels in a grid (3 columns x 5 rows). Each panel is a landscape rectangle with a thin black border, on a white page.

Style: simple hand-drawn stick figures with big round heads and small black oval eyes, thick clean black marker lines, white background, light grey shading only on objects. Use exactly one accent colour (red), only once, for the most important moment. No other colours.

Keep the SAME main character in every panel. Show one beat of my script per panel, in reading order (left to right, top to bottom). Use simple props and symbols (calendars, clocks, icons), and big bold hand-lettered numbers or words only where my script has a key number or phrase. No speech bubbles, no captions, no panel numbers.

My script:
[PASTE YOUR FULL SCRIPT HERE]
```

> [!TIP]
> Want a different look? Change the `Style:` line, e.g. *"chalk drawings on a blackboard"* or *"bold comic ink with flat colours"*.

---

## Prompt 2: the video (Claude)

Paste into Claude **together with your files**:

```text
You're my animation studio. I'm uploading:
- a voice-over file
- transcript.txt with the correct words
- a reference image: the visual style AND the storyboard (panels in reading order)
- a music track

Make one fully animated vertical video:
1. Format: 1080x1920, 30 fps, MP4 (H.264 + AAC), fully animated in the exact style of the reference image. Study the characters closely (proportions, line weight, faces) and build the look, characters and props from scratch to match.
2. Words: transcribe the voice-over for timing, but take every on-screen word from my transcript (speech-to-text mishears words).
3. Editing: hard cuts only, no fades. In the hook, a new shot every 1-2.5 s. After that, one shot per sentence or clause (1.5-4 s). Land key visuals on their spoken words, follow the storyboard panels in order, and end on a callback to the opening image, held to the end.
4. Characters: the same proportions in every shot and natural poses (elbows and knees bend the right way, feet on the ground, hands really holding props), with subtle life when idle (breathing, blinking). Show me a character sheet first.
5. Safe zones: keep faces, text and key objects centred, away from the top bar, the right-side buttons and the bottom caption area.
6. Subtitles: burnt in, word-by-word highlight, boxed style, sitting just above the caption area. First show me a sheet of 8 subtitle styles and let me pick, then the colour.
7. Music: background track at 17% volume, no fade-in, cut to end with the video, fading out over the last 2 seconds.
8. Before the final render, show me stills of every shot.
9. Deliver the MP4, 4 thumbnails (1080x1920) in the same style with 3-4 words of big bold text, and a one-sentence description in the video's vibe, plus which thumbnail to lead with.

Check your own work (safe zones, poses, subtitle timing, audio sync) before sending, and tell me any assumptions you made.
```

> [!TIP]
> Want it hands-off? Replace points 4 and 8 with: *"Don't wait for me, render everything right away."*
> On the free plan, change "4 thumbnails" to "1 thumbnail" to save usage.

### ⭐ Pro add-on: 3 hook versions

Upload all 3 voice-overs and paste this **under** Prompt 2:

```text
Change of plan: I'm uploading 3 voice-over files instead of one. Each starts with a different hook (Hook 1, 2, 3 in my transcript), then the exact same body recording. Make one video per voice-over. Check that the body is the same take in every file, render it ONCE and reuse it frame for frame, so the versions are identical after the hook; only the hook shots differ. On the subtitle sheet, show one row per version with its own hook, and let me pick a style per version. Work in parallel where you can.
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Upload fails | Each file has to be under 30 MB. Export music as MP3 or trim it. |
| Wrong words in the subtitles | Upload `transcript.txt` and tell Claude *"use my transcript for every on-screen word"*. |
| Hit the usage limit (free plan) | Wait for it to reset, then type **"continue"** in the same chat. Next time, skip the review rounds and ask for 1 thumbnail. |
| Something's hidden behind Instagram's buttons | Ask: *"keep everything inside the safe zone, away from the right-side buttons and the bottom caption area"*. |
| Characters look off | Say exactly what's wrong (arm bend, proportions, a hat) and ask for a new character sheet before rendering. |
| ChatGPT says you hit the image limit | Free accounts get a few images a day, so try again after it resets. |
| Claude stops partway | Type **"continue"** in the same chat. |
| ⭐ Pro: versions differ after the hook | The body audio has to be the exact same recording in every file. |

---

Made by **@dot.flicks**. If this helped, follow for more AI video breakdowns.
