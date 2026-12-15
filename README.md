# Video Studio

A Claude plugin for professional video editing on your own computer. 95 skills:

- **video-director**: give it footage and a loose goal ("edit this for Instagram"); it watches, decides what the video should be and runs the whole edit.
- **video-studio-core**: the engine. Transcribes, cuts, reframes, grades colour (39 LUTs), renders motion graphics, mixes sound and delivers platform exports with subtitles and QC.
- **Genre skills** (vlog, podcast-episode, wedding-highlight, retention-reel, ...) decide how it is cut.
- **Style skills** (halo-cut, chaos-stack, depth-type, ...) set the look of captions and graphics.

## Install

In Claude Code (terminal, desktop app or IDE):

```
/plugin marketplace add misjay/video-studio
/plugin install video-studio@video-studio
```

Then restart Claude Code.

## One-time setup on your computer

The editing runs locally with Python and FFmpeg:

```bash
pip install faster-whisper playwright numpy pillow opencv-python mediapipe
python -m playwright install chromium
# FFmpeg (full build) on PATH:  winget install ffmpeg  |  brew install ffmpeg  |  sudo apt install ffmpeg
```

Ask Claude to "check the Video Studio setup" and it runs `video-studio-core/scripts/check_env.py`, which prints the exact fix for anything missing.

## Use

Drop a clip in a folder and say "edit this video", or name a style: "make this a retention reel with the halo-cut look".

## Update

`/plugin marketplace update video-studio`, then restart.
