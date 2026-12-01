<div align="center">

<img src="assets/hero.svg" alt="Poster Studio" width="100%"/>

# 🎨 Poster Studio

**`poster-studio` — a tool to make posters and videos without designers.**

Type your text, pick an icon, press a button — get a ready-to-post **PNG** or a **10-second animated video**.

![Single file](https://img.shields.io/badge/single%20file-HTML-035398?style=for-the-badge&logo=html5&logoColor=white)
![No build](https://img.shields.io/badge/no%20build-no%20backend-fed809?style=for-the-badge&labelColor=343434)
![Vanilla JS](https://img.shields.io/badge/vanilla-JavaScript-035398?style=for-the-badge&logo=javascript&logoColor=white)
![RTL](https://img.shields.io/badge/Arabic-RTL%20ready-fed809?style=for-the-badge&labelColor=343434)
![SVG](https://img.shields.io/badge/icons-100%25%20SVG-035398?style=for-the-badge&logo=svg&logoColor=white)

<img src="assets/divider.svg" alt="" width="100%"/>

</div>

## ✨ What is it?

**Poster Studio** is a one-file web tool built for the **Faculty of Engineering Student Union (CESU)**. It turns announcements into branded, animated posters in seconds, so union members can publish news, activity ads, admin notices and complaint-platform guides **without waiting for a designer**.

Open `poster-studio.html` in Chrome/Edge, edit the text, and download the result. No install, no server, no account.

## 🖼️ Made with the tool

<div align="center">

| Registration poster | Announcements poster | First draft |
|:---:|:---:|:---:|
| <img src="assets/sample-registration.jpg" width="260" alt="Batch representatives registration poster"/> | <img src="assets/sample-announcements.jpg" width="260" alt="Solved problems announcement poster"/> | <img src="assets/sample-draft.jpg" width="200" alt="Early draft of the announcements poster"/> |
| Step cards, QR code and a call-to-action bar | Five colour-alternating cards with icons and the union banner | An early draft: the same content, iterated in minutes |

</div>

## 🚀 Features

- 🧩 **5 ready templates** — long announcements, 3:4 notice, activity ad, admin alert, complaints platform.
- ✍️ **Live editor** — every field updates the preview instantly; add, delete and reorder cards.
- 🎭 **18 built-in SVG icons** — recolour automatically to match each card. Upload your own SVG/image or paste raw SVG code.
- 🎬 **Animated preview** — cards rise in, the hero icon pulses with ripple rings, the footer shines, decorations float.
- 🖼️ **PNG export** — a static, crisp image at the exact template size.
- 📹 **10-second video export** — 720p or 1080p at 10 / 15 / 24 fps, recorded straight from the browser (MP4 or WebM).
- 🎨 **Brand controls** — primary / accent / dark colours, footer text, header logo (4 included + upload your own).
- 🌄 **Custom backgrounds** — upload an image, or copy the built-in **AI prompt** sized exactly for the template, generate a background elsewhere and drop it in.
- 🌍 **Arabic-first** — RTL layout, Cairo font, Arabic UI.
- 📦 **Zero setup** — a single HTML file; works from your desktop or any static host.

## 🧭 How it works

<img src="assets/workflow.svg" alt="Pick a template, edit, preview, export" width="100%"/>

1. **Pick a template** from the tabs above the editor.
2. **Edit** titles, cards, dates and links; choose icons and card colours.
3. **Preview** the animated poster scaled to your screen.
4. **Export** a PNG or a 10-second video.

## 📐 Templates

| Template | Size | Best for |
|---|---|---|
| 📜 Long announcements | 1080 × auto | Lists of updates, solved problems, news digests |
| 🖼️ 3:4 notice | 1080 × 1440 | General announcements with 3 cards |
| 🎉 Activity ad | 1080 × 1350 | Workshops, trips, events: date / time / place chips + CTA |
| ⚠️ Admin alert | 1080 × 1080 | Deadlines and urgent notices |
| 💬 Complaints platform | 1080 × 1920 | Step-by-step guides with a link and QR slot (story format) |

## 🎞️ How video export works

There is no server and no video library. The tool:

1. Clones the poster off-screen and **pauses every CSS animation** with the Web Animations API.
2. Steps the timeline frame by frame and renders each frame with **html2canvas**.
3. Plays the captured frames onto a `<canvas>` and records it with **`captureStream()` + `MediaRecorder`**.
4. Hands you the finished `.mp4` / `.webm` file to download.

> Keep the tab open while it renders. Higher resolution and fps mean longer processing.

## 📚 Libraries & technologies

| Name | Version | Used for | Source |
|---|---|---|---|
| [html2canvas](https://html2canvas.hertzen.com/) | 1.4.1 | Rendering the poster to a canvas (PNG + video frames) | CDN (cdnjs) |
| [Cairo](https://fonts.google.com/specimen/Cairo) | Google Fonts | Arabic / Latin typography | Google Fonts |
| Canvas API | native | Frame compositing and JPEG/PNG encoding | Browser |
| MediaRecorder + `captureStream()` | native | Recording the video | Browser |
| Web Animations API | native | Pausing and stepping animations for frame capture | Browser |
| FileReader API | native | Uploading logos, backgrounds and icons | Browser |
| Inline SVG | native | The whole icon set and the decorative shapes | Built in |

No frameworks, no bundler, no `npm install`.

## ▶️ Getting started

```bash
# 1. Get the file
git clone <your-repo-url>
cd poster-studio

# 2. Open it
open poster-studio.html        # macOS
start poster-studio.html       # Windows
xdg-open poster-studio.html    # Linux
```

Or just double-click `poster-studio.html`. You can also host it on GitHub Pages or any static host.

## 🌐 Requirements

- A modern desktop browser. **Chrome or Edge is recommended**, especially for video export.
- **Internet on first load** to fetch html2canvas and the Cairo font. PNG and video export need html2canvas.
- On phones, if the download button does nothing, long-press the preview image and save it.

## 🛠️ Customising

| What | Where |
|---|---|
| Brand colours | ⚙️ General settings → three colour pickers |
| Footer text | ⚙️ General settings → footer field |
| Logo | ⚙️ General settings → pick one or upload yours |
| Add an icon to the library | the `IC` object in the script (24 × 24 stroke paths) |
| Add a template | add entries to `F` (defaults), `BODY` (layout) and `SCH` (editor fields) |
| Background scene prompts | the `SCENE` object |

## 🗂️ Repository layout

```
poster-studio/
├── poster-studio.html     # the whole tool (HTML + CSS + JS)
├── README.md
└── assets/                # README images and SVG banners
```

## 🤝 Contributing

Ideas and pull requests are welcome: new templates, new icons, English UI, more export formats.

<div align="center">

<img src="assets/divider.svg" alt="" width="100%"/>

Made with 💙💛 for **CESU — Faculty of Engineering Student Union**

</div>
