# Bursa Öğrenme Merkezi VR — WebXR Architecture Presentation

**A browser-based VR presentation of an architecture studio project**, the Bursa Learning Center (Öğrenme Merkezi). Juries and visitors can walk freely through the building, look around 360° panoramas, browse a render gallery and watch a video tour — on a phone, a laptop or a Meta Quest headset via WebXR. No app install.

**Live demo:** https://claude.ai/artifact/N9W6K4q2mo44HBriJstV7o

> 🇹🇷 Bursa Öğrenme Merkezi mimari projesinin sanal gerçeklik sunum sayfası. Binada serbest yürüme, 360° panoramalar, gündüz / altın saat / mavi saat / yağmurlu / gece render galerisi ve video turu. Quest gözlüğünde WebXR ile açılır.

## Why

Architecture juries usually see a project on printed boards. This repo is a template for presenting a student project as a walkable space instead — built with plain HTML + three.js + WebXR so other students can reuse it for their own models.

## Pages

| File | What it does |
|---|---|
| `index.html` | Entry page: choose walk, panoramas, gallery or video |
| `gez.html` | Free walk through the 3D model (three.js + WebXR, Quest controllers) |
| `pano.html` | 360° panorama viewer |
| `galeri.html` | Render gallery with light presets (day, golden hour, blue hour, rain, night) |
| `tur.html` + `tur.json` | Guided tour with stops and narration |

## Assets

The 3D model, panoramas, renders, audio and video (~100 MB) are **not included** in this repo because of size limits. The pages expect them in `img/`, `pano/`, `render*/`, `ses/`, `model.wasm` etc. — see the live demo for the full version, or drop in your own project's exports with the same file names.

## Run it

```bash
python3 -m http.server 8000
# open http://localhost:8000 (or from a Quest browser on the same network)
```

## Author

Ahmet Eren Ayten — architecture student, Bursa Technical University.

## License

MIT (code). Project design, renders and model © Ahmet Eren Ayten.
