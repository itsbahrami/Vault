```sh
shuku ./sth.mp4
```

```powershell
Get-ChildItem -Filter "*.ogg" | ForEach-Object {
    $newName = $_.BaseName + ".mp3"
    ffmpeg -i $_.FullName -codec:a libmp3lame -q:a 2 $newName
}
```
