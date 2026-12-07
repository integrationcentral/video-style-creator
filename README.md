# Video Style Creator

A Claude Code skill that interviews you about how your videos should look, shows each choice on your own footage, and packages a personal video-style skill: captions, logo placement, on-screen text, motion, pace, transitions, color look, sound feel, and opens and closes.

It sets a branded look. It does not cut, clean up, or export video.

## Install

Download the latest ZIP:

https://github.com/integrationcentral/video-style-creator/releases/latest/download/video-style-creator.zip

**Mac (Terminal)**

```bash
mkdir -p ~/.claude/skills
unzip ~/Downloads/video-style-creator.zip -d ~/.claude/skills
```

**Windows (PowerShell)**

```powershell
mkdir -Force "$HOME\.claude\skills"
Expand-Archive "$HOME\Downloads\video-style-creator.zip" -DestinationPath "$HOME\.claude\skills"
```

Then open Claude Code inside your brand folder, type `/skills` to check it's listed, and say:

> Use Video Style Creator to build my video style skill.

## Needs

Claude Code, FFmpeg, and Python 3.
