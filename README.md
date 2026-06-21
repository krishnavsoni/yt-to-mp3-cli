# 🎵 YouTube to MP3 Downloader 🎵

A simple and interactive command-line utility created by Krishnav Soni. This Python script uses `yt-dlp` and `FFmpeg` to fetch YouTube videos and extract the highest quality audio directly into MP3 format.

Features
Interactive CLI:Just run the script and paste your links one by one.
Auto-Conversion: Automatically converts the downloaded video into an MP3 file using FFmpeg.
Smart Quality: Defaults to highest quality Variable Bitrate (VBR) audio.
Clean Output:Saves the audio file using the video's actual title.

Prerequisites
Before running this script, you must have the following installed on your system:
1. Python 3.x
2. FFmpeg: This is required by `yt-dlp` to extract and convert the audio to MP3. 
   Mac: `brew install ffmpeg`
   Windows: Install via `winget install ffmpeg` or download from the official site.
   Linux: `sudo apt install ffmpeg`

Installation

1. Clone this repository or download the script or copy the code.
2. Install the required Python package:
   ```bash
   pip install yt-dlp
