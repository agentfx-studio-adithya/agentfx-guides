# Set up Claude as your video editor (free, 1 message)

> You commented **SETUP** on [@agentfx.studio](https://www.instagram.com/agentfx.studio/). Here it is.

<p><img src="maker.jpg" alt="The agent behind @agentfx.studio, in his office" width="64" height="64" style="border-radius:50%;vertical-align:middle;margin-right:10px"> <b>Made by <a href="https://www.instagram.com/agentfx.studio/">@agentfx.studio</a></b>: a Dubai off-plan agent who edits his own reels this way.</p>

You make 1 folder and paste **1 message**. Claude installs the tools, makes the other folders and writes its own rules. You just click **Allow** when it asks.

After that, every reel is: drop your clip in a folder, type 1 line, check the stills, say OK.

**You need:** a Mac or Windows laptop, a Claude **Pro or Max** plan (the free plan has no Claude Code), and about 20 minutes, once. Every tool it installs is free.

## 1. Open Claude

1. Install the Claude **desktop app** from [claude.ai/download](https://claude.ai/download) and sign in. Not the browser: the browser can't reach the files on your computer.
2. On your computer, make 1 folder called **Reel Studio**.
3. In the app, open the **Code** tab, start a new session, choose **Local**, and pick the Reel Studio folder.

## 2. Paste this, once

Copy the whole box, paste it into the Code tab, and press Enter.

```
Set me up so I can edit my reels with you. Do all of it in one go. Only stop to ask me
for permission, my Instagram handle and my caption colour.

1. Install these free tools for my user (ask before anything needs my password):
   ffmpeg, Whisper with word timings (whisper.cpp or faster-whisper, whichever installs
   cleanly here, with a model that's good with accents), Node.js LTS with a Remotion
   project in a folder called "studio", and yt-dlp.
2. Make 3 folders here: RAW FOOTAGE (I drop my clips here: never change or delete them),
   REFERENCES (reels I like, for style only) and FINAL (finished reels only). Keep
   everything else inside "studio".
3. Write a CLAUDE.md with my rules: 1080x1920, 30 fps, voice at -14 LUFS. Captions 1 to 3
   words at a time, bold, key words in my colour, kept clear of my face. My handle small at
   the bottom. Never invent numbers: every number on screen is one I say. Show me 6 stills
   before every final render.
4. Save a skill called study-style: look at frames from every reel in REFERENCES (one
   every 1 to 2 seconds) and read what's said, then write BRAND.md, my brand sheet:
   caption look, cut pace, zooms, text on screen, colours, music mood and hook style.
   Use my colours and my handle. Learn the style, never copy anyone's graphics or words.
5. Save a skill called make-reel that follows CLAUDE.md and BRAND.md and edits any clip
   in RAW FOOTAGE: clean the voice
   (high-pass 80 Hz, gentle noise reduction, two-pass loudness to -14 LUFS), transcribe it
   with word timings, ask me about names, prices and places you're unsure of, cut the dead
   air, the "umm"s and the retakes (keep the last good take), add the captions, show me 6
   stills, and render to FINAL after my OK. When I ask for changes, add them to the skill
   so it remembers how I like it.
6. Test every tool once. Then tell me in 1 line: "Ready. Put 3 to 5 reels you like in
   REFERENCES and type /study-style, then drop a clip in RAW FOOTAGE and type /make-reel."
```

Claude asks before it runs anything on your computer: read what it wants to do, then click Allow. If something fails, just type **fix it**.

## 3. Teach it your style

Put 3 to 5 reels from creators whose editing you like into **REFERENCES**, then type:

```
/study-style
```

Claude studies how they're edited and writes your brand sheet, **BRAND.md**. Every edit follows it. Read it, and change anything in plain words.

## 4. Edit a reel

Drop a vertical clip of you talking into **RAW FOOTAGE**, then type:

```
/make-reel
```

Claude cuts the pauses and retakes, cleans your voice, adds captions, and shows you 6 stills before it renders. Don't like something? Say it in plain words ("captions bigger", "cut the first sentence"), like you would to an editor. Say OK, and your reel lands in **FINAL**.

## Add effects (optional, free)

Want your price on a tag next to your face, a payment plan bar, a skyline behind you? Add the free **Agent FX Starter**: 7 effects and 2 caption styles made for property agents' talking-head reels.
**[Install the free Agent FX Starter](https://agentfx-studio-adithya.github.io/agentfx-guides/setup/?source=claude-editing-setup)**, then type `/fx auto <your clip>`.

## If something goes wrong

- **Anything at all**: paste the error into the Code tab and type "explain this simply and fix it".
- **Mac says an app "can't be opened"**: right-click it, choose Open, then Open.
- **Windows says "Windows protected your PC"**: click More info, then Run anyway, for files you started yourself.
- **Claude Code bills you per message instead of using your plan**: you probably have an `ANTHROPIC_API_KEY` set. Ask Claude: "Am I using my subscription or an API key?"
- **Captions spell a name wrong**: tell Claude the right spelling once and ask it to add the word to CLAUDE.md.

## Good to know

- The editing runs on your own computer, and your clip files stay there. Claude only sees the stills and the words it reads while it works.
- Remotion is free for individuals and for companies of up to 3 people. Bigger companies need a Remotion company licence: check [remotion.dev/license](https://www.remotion.dev/license).
- Use music you have the rights to. A copyrighted song can get a reel muted.

---
[Back to all guides](../) | Runs in Claude. Not affiliated with Anthropic, Remotion or the tools above.

<script>
// A Copy button above every code box (the guide site has none of its own).
document.querySelectorAll("pre").forEach(function (pre) {
  var b = document.createElement("button");
  b.type = "button";
  b.textContent = "Copy";
  b.style.cssText = "display:block;margin:0 0 6px auto;padding:8px 14px;font:600 14px/1 system-ui,sans-serif;" +
    "border:1px solid #888;border-radius:8px;background:#fff;color:#111;cursor:pointer";
  b.addEventListener("click", function () {
    var t = (pre.querySelector("code") || pre).innerText;
    navigator.clipboard.writeText(t).then(function () {
      b.textContent = "Copied";
      setTimeout(function () { b.textContent = "Copy"; }, 1500);
    }, function () { b.textContent = "Select the text and copy it"; });
  });
  pre.parentNode.insertBefore(b, pre);
});
</script>
