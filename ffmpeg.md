convert mp4 with video + webm with audio to an mp4 with video and audio

```bash
ffmpeg -i unreal_tournament_99_atmosphere_mix-na.mp4 -i unreal_tournament_99_atmosphere_mix-na.webm -c:v vp9 -c:a libopus -ac 2 output.mp4
```

mkv to mp4

```bash
# -c codec
ffmpeg -i example.mkv -c copy example.mp4
```
