# Set up Claude as your video editor (free, from zero)

> You commented **SETUP** on [@agentfx.studio](https://www.instagram.com/agentfx.studio/). Here's the full setup, step by step.

<p><img src="maker.jpg" alt="The agent behind @agentfx.studio, in his office" width="64" height="64" style="border-radius:50%;vertical-align:middle;margin-right:10px"> <b>Made by <a href="https://www.instagram.com/agentfx.studio/">@agentfx.studio</a></b>: a Dubai off-plan agent who edits his own reels this way.</p>

By the end, you drop a clip of yourself talking into a folder and Claude does the edit:
- it cuts the pauses and the retakes,
- it cleans your voice,
- it adds captions word by word,
- it saves a vertical reel, ready to post.

Next time it's 1 line.

**Time:** about 30 minutes, once. **Cost:** your Claude plan. Every tool below is free.

## What you need

- A Mac (Apple silicon or Intel) or a Windows 10/11 laptop
- About 5 GB of free space
- A Claude **Pro or Max** plan. The free plan doesn't include Claude Code, and Claude Code is what edits.
- A vertical clip of you talking, 10 to 60 seconds, filmed on your phone

## Step 0. Get Claude

1. Get Pro or Max at [claude.com/pricing](https://claude.com/pricing).
2. Install the Claude desktop app from [claude.ai/download](https://claude.ai/download) and sign in.
3. On your Desktop, make a folder called **Reel Studio**.
4. In the Claude app, open the **Code** tab and choose the Reel Studio folder.

From here on, you paste prompts into that Code tab. Claude asks before it runs anything on your computer: read what it wants to do, then allow it.

## Step 1. Install the editing tools (prompt 1)

Copy and paste:

```
Set up this folder as my video editing studio. Install these free tools on my computer,
for my user only where you can, and ask me before anything needs my password:
1. ffmpeg (cutting, audio, encoding)
2. Whisper for word-level timestamps: use whisper.cpp or faster-whisper, whichever installs
   cleanly here, with a model that's accurate for English with an accent
3. Node.js LTS and a fresh Remotion project in a subfolder called "studio" (for captions and
   motion graphics)
4. yt-dlp (to download my own clips from a link)
When you're done, run each tool once and show me a table: tool, version, where it lives, OK or not.
Explain any problem in one plain sentence.
```

It takes 10 to 20 minutes. If something fails, paste the error back and say "fix it".

## Step 2. Build your studio (prompt 2)

```
Make my studio:
- folders: RAW FOOTAGE (my clips go here, never change or delete them), FINAL (finished reels
  only), BRAND (my logo, fonts, colours), work (scratch files)
- a CLAUDE.md with my rules:
  - output 1080x1920, 30 fps, H.264, voice at -14 LUFS
  - captions: 1 to 3 words at a time, bold, key words in [MY COLOUR], kept clear of my face
  - my handle [@MYHANDLE] small at the bottom
  - never invent numbers: every number on screen is one I say in the clip
  - show me stills before the final render
Ask me for my colour and handle first.
```

## Step 3. Your first edit (prompt 3)

Put a clip in RAW FOOTAGE, then:

```
Edit RAW FOOTAGE/<my clip name>:
1. Clean the voice: high-pass around 80 Hz, gentle noise reduction, then a two-pass loudness
   normalise to -14 LUFS.
2. Transcribe it with word timings. Show me the words you're unsure about (names, prices,
   places) and wait for my fix.
3. Cut the dead air, the "umm"s and the retakes. Keep the last good take of each line.
4. Add captions per CLAUDE.md, synced to the words.
5. Show me 6 stills from different moments. After my OK, render to FINAL.
```

Check the stills. Say what to change in plain words ("captions bigger", "cut the first sentence"). Then say OK.

## Step 4. Make it 1 line (prompt 4)

```
Save everything we just did as a skill called make-reel, so next time I only type
/make-reel <clip>. Include the fixes I asked for in this edit, so it remembers how I like it.
```

From now on: drop a clip, type `/make-reel my-clip.mp4`, check the stills, say OK.

## Step 5. Add effects (optional, free)

Want your price on a tag next to your face, a payment plan bar, a skyline behind you? Add the free **Agent FX Starter**: 7 effects and 2 caption styles made for property agents' talking-head reels.
**[Install the free Agent FX Starter](https://agentfx-studio-adithya.github.io/agentfx-guides/setup/?source=claude-editing-setup)**, then type `/fx auto <your clip>`.

## If something goes wrong

- **Mac says an app "can't be opened"**: right-click it, choose Open, then Open.
- **Windows says "Windows protected your PC"**: click More info, then Run anyway, for files you started yourself.
- **Claude Code bills you per message instead of using your plan**: you probably have an `ANTHROPIC_API_KEY` set. Ask Claude: "Am I using my subscription or an API key?"
- **Captions spell a name wrong**: tell Claude the right spelling once and ask it to add the word to CLAUDE.md.
- **Anything else**: paste the error into the Code tab and say "explain this simply and fix it".

## Good to know

- Everything runs on your own computer. Your clips don't get uploaded anywhere for editing.
- Remotion is free for individuals and for companies of up to 3 people. Bigger companies need a Remotion company licence: check [remotion.dev/license](https://www.remotion.dev/license).
- Use music you have the rights to. A copyrighted song can get a reel muted.

---
[Back to all guides](../) | Runs in Claude. Not affiliated with Anthropic, Remotion or the tools above.
