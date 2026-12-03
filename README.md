# Clip & Sound Studio — PWA

A browser-based video cutter and audio overlay tool. It uses the processing engine bundled in `index.html` from the supplied Video Cutter HTML, with a redesigned responsive interface and transition controls.

## Features

- Select a source video and set start/end timestamps.
- Export the selected range as MP4 and MP3.
- Add the extracted audio (or a separately uploaded audio/video file) to a photo or video.
- Repeat audio when the destination video is longer.
- Visual effects: fade in/out, gentle zoom, and slide-in.
- Optional audio fade in/out.
- Dark/light theme toggle.
- Installable PWA with an offline app shell.
- Media is processed locally in the browser; files are not uploaded to a server by this app.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example `clip-sound-studio`).
2. Upload **all files in this folder** to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the HTTPS Pages URL on your phone or computer.
7. On Android Chrome, use the browser menu → **Install app** or **Add to Home screen**. On iPhone Safari, use **Share → Add to Home Screen**.

The service worker and installation prompt require HTTPS (GitHub Pages provides HTTPS) or localhost. Opening `index.html` directly as a `file://` URL will still allow the editor to run in supported browsers, but PWA installation/offline caching will not be available.

## Browser notes

- Use a current desktop Chrome/Edge browser for the broadest codec support and best performance.
- Media decoding/encoding depends on browser codec support, available memory, and device performance. Large/4K files can be slow or fail on phones; try shorter clips or lower-resolution source files if needed.
- The MP4 export path uses browser-supported AVC video and AAC/MP3 audio encoders. MKV and some uncommon codecs may not be supported on every device.
- Keep the tab open while processing. Do not lock the device or close the browser during export.

## Third-party notices

The supplied HTML includes bundled Mediabunny code and an MP3 encoder. Its embedded source notices identify Mediabunny as MPL-2.0 and LAME as LGPL. Preserve the bundled notices in `index.html`; review the corresponding license terms before redistributing modified bundles. Project references: https://mediabunny.dev/ and https://www.mozilla.org/en-US/MPL/2.0/.

## Privacy and copyright

This app performs media processing locally in your browser. It does not bypass DRM or access controls. Only edit or share videos, music, images, and other media that you own or are authorized to use.

## Mobile time input

- Start and end time fields use the full text keyboard on mobile, so the colon in timestamps such as `01:29` is available.
