# Video Style Creator

A skill for Claude Code or ChatGPT (Work mode) that interviews you about how your videos should look, shows each choice on your own footage, and packages a personal video-style skill: captions, logo placement, on-screen text, motion, pace, transitions, color look, sound feel, and opens and closes.

It sets a branded look. It does not cut, clean up, or export video.

## Install

**Claude (easiest, Mac or Windows).** Open the Claude desktop app, click **Code**, choose your brand folder with **Open folder…**, and say:

> Install the video-style-creator skill from github.com/integrationcentral/video-style-creator as a personal skill, so it works in any folder. Then check that FFmpeg and Python are installed, and install anything missing.

Click **Allow** as it works, then start a new session in the same folder.

### Manual install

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

Then open Claude Code inside your brand folder, type `/skills` to check it's listed, and say the prompt below.

### ChatGPT (desktop app)

Keep the ZIP zipped. In ChatGPT, go to Plugins, switch the toggle to Skills, click Add, then Upload, and pick the ZIP. Then select ChatGPT, switch the toggle to Work, click + in the message box to connect your brand folder, and say:

> Use Video Style Creator to build my video style skill.

## Needs

Claude Code or the ChatGPT desktop app (Work mode), FFmpeg, and Python 3.
