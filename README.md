# Video to GIF

Turn a few seconds of a video into a looping GIF. Set the start and end, the width, the frame rate, and a caption. No upload, no watermark, nothing to install.

**[Try the live online demo](https://xnian.app/files/video-to-gif/?utm_source=github&utm_medium=referral&utm_campaign=video_to_gif)**

## Run locally

Download this repository, extract it, and serve its directory with Python 3.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Keep all repository files together. The application is ready to use without a build step. A current browser is required. Camera and microphone tools require browser permission and a secure origin such as localhost or HTTPS. Video features depend on browser codec support and available memory.

## Source

- index.html contains the English interface.
- app.js contains the readable application logic and bundled dependencies.
- styles.css contains the responsive styling.

## Privacy

Files are processed on your device. The standalone tool contains no analytics or upload endpoint. Demo links open XNian Studio with GitHub referral parameters.

## How to turn a video into a GIF

1. **Drop your video.** Click the page or drag the file onto it. MP4, WebM, MOV, and MKV files work, and the video plays on the page so you can find the moment.
2. **Choose the part and the look.** Move the start and end sliders, or pause the video at the right moment and press the button that takes that time. Set the width and the frames per second, soften colour bands if the video has gradients, and add a caption if you want one. The page estimates the size before it starts.
3. **Make the GIF and download it.** Watch the progress line, check that the loop looks right, then download the file. If the GIF turns out too large, the same clip can be saved as a much smaller MP4.

## Frequently asked questions

### Why is my GIF so large?

A GIF stores every frame as a full drawing, while a video only stores what changed. A GIF is often ten to fifty times larger than an MP4 of the same clip. Keep the clip short, the width small, and the frame rate low: three to five seconds at 480 px and 12.5 frames per second is the sweet spot for chat and web pages.

### How long can the clip be?

A clip can be up to 60 seconds. Longer clips make files that browsers play slowly or refuse to play at all. If a moment needs more than a minute, a video format such as MP4 is the better choice.

### What frame rate should I pick?

10 to 15 frames per second looks smooth enough for most loops and keeps the file small. 20 and 25 look smoother and can be worth it for fast motion. 5 frames per second suits stop-motion and simple animations.

### Does a GIF have sound?

No, the format has no sound. The page can save the same clip as an MP4 without sound, or you can keep the sound by converting the whole video instead.

### Why do the colours of my GIF look a little off?

A GIF can hold only 256 colours per frame. The tool picks the 256 colours each frame uses most, and the setting for softening colour bands helps with skies, shadows, and other gradients.

### Which videos can I use?

Any common video file that your browser can read: MP4 and MOV from phones and cameras, WebM from screen recordings, and MKV. Very large videos take longer, because every frame of the clip has to be read.

### Are my videos uploaded?

No. The GIF is made by your browser on your own device. You can switch off your internet connection after the page has loaded and it still works.

## License

MIT © 2026 MZCretin. See [LICENSE](LICENSE). Bundled dependencies retain their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
