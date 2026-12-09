# 🌌 NEONWAVE 3D - Audio Visualizer & 1080p Video Studio

> **Created by [Caio Caso](https://github.com/CaioCaso)**  
> 🌐 **Live Official Site**: **[https://neonwave-3d.onrender.com](https://neonwave-3d.onrender.com)**

A hypnotic and deeply satisfying procedural 3D audio visualizer with **YouTube** music support, synchronized **3D Kinetic Lyrics**, ultra-precise kick/bass transient detection, and direct video export in **1080p Full HD (60 FPS)** — **0% AI tokens spent**.

---

## 🚀 Access the Tool Online (Primary Option)

No installation required to get started:

👉 **[CLICK HERE TO OPEN NEONWAVE 3D](https://neonwave-3d.onrender.com)**

Just open the link above in any browser (desktop, tablet, or mobile) to:
1. Paste YouTube links or upload your own audio files.
2. Explore 6 3D graphical scenes and 5 neon color palettes.
3. Watch synchronized lyrics floating in 3D space.
4. Record and download your videos in **1080p HD (16:9 or 9:16 Shorts/Reels)** ready to share on social media!

---

## 💻 Run Locally on Your Computer (Option 2 - Local / Offline)

If you prefer running the tool directly on your machine for local or offline use:

### On Windows (1 Click)
Just **double-click** the executable script:
```
iniciar.bat
```
It will start the local server and automatically open your browser at `http://localhost:3000`.

### Via Terminal (Linux, Mac, Windows)
1. Clone the repository:
```bash
git clone https://github.com/CaioCaso/neonwave-3d.git
cd neonwave-3d
```

2. Install dependencies:
```bash
npm install
```

3. Start the application:
```bash
npm start
```
Open in your browser: **`http://localhost:3000`**

---

## ✨ Key Features

- 🎵 **YouTube Music Support**: Paste any YouTube link (`watch?v=...` or `youtu.be/...`) and the audio is streamed in real time without Web Audio API CORS issues.
- 🎤 **3D Kinetic Lyrics (Lyric Video Studio)**:
  - Three-dimensional lyrics floating in WebGL space with neon glow (*Unreal Bloom*).
  - Automatic synchronized lyrics (LRC) lookup via the LRCLIB API.
  - Built-in editor with fine sync adjustment (`-0.5s` / `+0.5s`) or manual pasting of custom lyrics.
  - Instant lyrics reset when switching between different tracks.
- ⚡ **Ultra-Precise Bass & Beat Detection**:
  - 2048-sample FFT analyzer (~21.5 Hz per bin) and spectral-flux kick drum transient detection (zero lag).
  - Dynamic **KICK** indicator and live **BPM** counter.
- 🎬 **1080p HD (60 FPS) Video Recording & Export**:
  - Choose between **1080p HD Landscape (1920x1080)** and **1080p Shorts / Reels (1080x1920)** at 28 Mbps.
  - Built-in video preview player before downloading.
- 👁️ **Zen Mode with Persistent Floating Button**:
  - Floating button in the bottom-right corner that stays visible on screen to restore the interface anytime (or press **H**).
- 🌀 **6 Procedural 3D Scenes**:
  - `🎤 3D Kinetic Lyrics`: Floating 3D typography reactive to bass frequencies.
  - `🌀 Cyber Tunnel`: Wormhole tunnel with 60 concentric polygonal rings.
  - `🔮 Organic Bio-Core`: Icosahedral sphere with organic deformation and 64 radial equalizer bars.
  - `🌅 Synthwave Sunset`: 80s retro grid rippling to the beat with a segmented neon sun.
  - `🌌 Quantum Galaxy`: 12,000-particle spiral with gravitational expansion on beats.
  - `🏙️ Equalizer Metropolis`: 3D matrix of 196 neon skyscrapers.
- 🎨 **5 Aesthetic Palettes**: *Cyberpunk*, *Synthwave*, *Matrix*, *Solar Inferno*, and *Cosmic Violet*.

---

## 🛠️ Tech Stack

- **Three.js** (WebGL 3D Rendering, EffectComposer, UnrealBloomPass, OrbitControls)
- **Web Audio API** (AudioContext, AnalyserNode FFT 2048, Procedural Synthwave Generator)
- **Node.js & Express** (YouTube audio streaming proxy and Lyrics API)
- **Vite** (Ultra-fast ES module bundling and build)
- **Tailwind CSS** (Responsive glassmorphic interface)
- **LRCLIB API** (Open synchronized lyrics search)

---

## 👤 Author

**Caio Caso**
- GitHub: [@CaioCaso](https://github.com/CaioCaso)

---

## 📄 License
Distributed under the MIT License.
