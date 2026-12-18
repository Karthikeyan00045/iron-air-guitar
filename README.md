# IRON AIR — Browser Edition

A Netlify-ready browser conversion of the original Python/OpenCV Air Guitar. It uses the browser camera, MediaPipe Tasks Vision hand landmarks, Canvas glow rendering, and Web Audio plucked-string synthesis.

## Run locally

Because camera access requires a secure context, use a local web server rather than opening `index.html` directly:

```bash
python -m http.server 8000
```

Open http://localhost:8000 in Chrome or Edge and allow camera access.

## Deploy to Netlify

1. Create a GitHub repository and upload the contents of this folder.
2. In Netlify choose **Add new project → Import an existing project**.
3. Connect the GitHub repository.
4. Build command: leave blank. Publish directory: `.`
5. Deploy. Netlify supplies HTTPS, required for camera access.

You can also drag this folder (or its ZIP contents) into Netlify Drop.

## Camera / 4K notes

The app requests the selected resolution as an ideal camera mode and reads the actual dimensions supplied by the browser. A genuine 3840×2160 camera mode is required for genuine 4K. Browser, camera firmware, USB bandwidth, OS camera settings, and GPU capability can limit resolution or tracking speed. The app does not upscale lower-resolution camera frames and claim they are native 4K.

Video is recorded from the processed canvas as WebM (browser-native MediaRecorder format), not MP4. Chrome/Edge are recommended. Recording is local to the device; no camera feed is uploaded to a server.

## Controls

- Pinch thumb and index finger, drag, release: draw a string.
- Swipe index or middle fingertip through a string: play it.
- Clear strings / undo / sound toggle / record and download are available below the stage.
