# ✧ pixel booth ✧

a whimsical, pixel-themed photobooth — take 6 photos, pick your favorite 4, get a cute printable strip.

**🔗 Live site:** [asiyabeig.github.io/photobooth](https://asiyabeig.github.io/photobooth/)

---

## 📸 Screenshots

| Start | Select your 4 | Final strip |
|---|---|---|
| ![start screen](screenshots/start.png) | ![select screen](screenshots/select.png) | ![photo strip](screenshots/strip.png) |

---

## ✨ Features

- 🎀 pixel-art kawaii theme — sparkle stars, soft pink palette, pixel icons
- 🎬 curtain reveal animation when you enter the capture screen
- 📷 click-to-shoot camera with a 3-2-1 countdown, one photo at a time
- 🖼️ numbered pose boxes track your 6 shots as you take them
- 💕 pick exactly 4 of your 6 photos for the final strip
- 🌸 auto-generated printable strip with pixel decorations and a date stamp
- ⬇️ download the strip as a PNG, or print it directly
- 📤 automatic fallback to photo upload if camera access isn't available

## 🛠️ built with

plain HTML, CSS, and JavaScript — no frameworks. Uses the browser's `MediaDevices` API for the camera and the `Canvas` API to compose the final strip.

## 🚀 running it locally

no build step needed — it's a single HTML file.

```bash
git clone https://github.com/asiyabeig/photobooth.git
cd photobooth
```

then just open `index.html` in a browser, or serve it with a local server (e.g. VS Code's **Live Server** extension) so camera access works properly.

## 💌 made with love

a personal project, made just for the fun of it 🎀
