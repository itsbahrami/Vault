```sh
ffmpeg -i input.mp3 -c:a libmp3lame -b:a 128k -ar 44100 -ac 2 output.mp3
```

```sh
ffmpeg -i input.mp3 -c:a libmp3lame -b:a 64k -ar 22050 -ac 1 output.mp3
```
