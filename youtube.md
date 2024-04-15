## yt-dlp youtube download

```bash
 yt-dlp --list-formats <video id>
 yt-dlp --format 251 <video id> // medium audio only webm 48khz
 ffmpeg -i in.webm -codec:a libmp3lame -q:a 0 out.mp3 // webm to VBR mp3 max quality
```