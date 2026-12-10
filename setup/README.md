# Set up Agent FX in 15 minutes

## What you need
- A Mac (Apple silicon or Intel) or a Windows 10/11 PC
- Claude Pro or Max, with Claude Code in the Claude desktop app (step 0 below) or in the terminal
- Python 3.12 from [python.org](https://www.python.org/downloads/). Setup tells you if it's missing
- About 2 GB free and an internet connection for the first setup

## 0. Get Claude (skip this if you already use Claude Code)
New to Claude? This takes about 5 minutes.
1. **Get a paid plan:** Claude Pro or Max, at [claude.com/pricing](https://claude.com/pricing). The free plan doesn't include Claude Code, and Claude Code is what edits your reels.
2. **Install the Claude desktop app** for Mac or Windows from [claude.ai/download](https://claude.ai/download). Open it and sign in with the same account.
3. **Open the Code tab** in the app. If it asks for a folder, pick your Documents folder. You type everything below into this Code tab.

## 1. Download and unzip
[Download the free Starter](https://github.com/agentfx-studio-adithya/agentfx-starter/releases/latest/download/AgentFX-Starter.zip).
Unzip it and move the **AgentFX** folder somewhere it can stay:
- Mac: your Documents folder
- Windows: `C:\AgentFX`

## 2. Add it to Claude Code
Type these 3 lines in Claude Code (use your folder's path):
```
/plugin marketplace add ~/Documents/AgentFX
/plugin install agent-fx@agent-fx
/reload-plugins
```
Windows: `/plugin marketplace add C:\AgentFX`

## 3. Run setup
Ask Claude: **"Set up Agent FX"**. Or double-click `setup.command` (Mac) or `setup.bat` (Windows).
It takes 5 to 15 minutes the first time and ends with **READY**.

- Mac says it can't check the file? Right-click `setup.command`, choose Open, then Open.
- Windows shows "Windows protected your PC"? Click More info, then Run anyway.

## 4. Your first edit
Film 10 seconds on your phone, vertical, and say one real number. Then tell Claude:
> /fx auto ~/Desktop/my-clip.mp4

Claude shows you stills first. Say OK, and the reel is saved next to your clip.

## Something went wrong?
Ask Claude: **"Check my Agent FX setup"**. It runs a check and tells you what's missing, in plain words.

---
[Back to all guides](../) | Full Studio waitlist: opening soon on [@agentfx.studio](https://www.instagram.com/agentfx.studio/)

Made by @agentfx.studio. Runs in Claude. Not affiliated with Anthropic.
