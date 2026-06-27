# code/ — Repository-ready copy

This folder contains a repository-ready copy of the birthday card site and three media folders:

- `images/` — place JPG/PNG/GIF photos here
- `videos/` — place MP4/MOV/WebM files here
- `audio/` — place MP3/WAV/M4A audio files here

Helper script: `add_media.ps1` — run it from PowerShell with full paths to copy files into the correct subfolder, for example:

```powershell
# from inside the 'code' folder
.\add_media.ps1 "C:\Users\Muhammad Zubair\Pictures\foto1.jpg" "C:\Users\Muhammad Zubair\Music\lagu.mp3"
```

After placing the files, commit and push the `code/` folder to GitHub. If you want the page to be the published site root, rename `code/index.html` to `index.html` in the repository root.
