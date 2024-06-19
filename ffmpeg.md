convert mp4 with video + webm with audio to an mp4 with video and audio

```bash
ffmpeg -i unreal_tournament_99_atmosphere_mix-na.mp4 -i unreal_tournament_99_atmosphere_mix-na.webm -c:v vp9 -c:a libopus -ac 2 output.mp4
```