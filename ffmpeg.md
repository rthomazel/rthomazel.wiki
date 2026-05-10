convert mp4 with video + webm with audio to an mp4 with video and audio

```bash
ffmpeg -i unreal_tournament_99_atmosphere_mix-na.mp4 -i unreal_tournament_99_atmosphere_mix-na.webm -c:v vp9 -c:a libopus -ac 2 output.mp4
```

mkv to mp4

```bash
# -c codec
ffmpeg -i example.mkv -c copy example.mp4
```

---

## yt-dlp youtube download

```bash
 yt-dlp --list-formats <video id>
 yt-dlp --format 251 <video id> // medium audio only webm 48khz
 ffmpeg -i in.webm -codec:a libmp3lame -q:a 0 out.mp3 // webm to VBR mp3 max quality
```
