# ❤️ ASCII Heart Animation - "I Love You"

> Original project by [nam3surnam33uxui](https://github.com/nam3surnam33uxui/ascii-heart-animation) (MIT License). Rendered video: [`out.mp4`](out.mp4) — 23.8s, 60fps, 720x704, rendered from `heart_ascii.py`.

English

---

<a name="english"></a>
## 🇬🇧 English

A stunning procedural ASCII art animation that creates a 3D beating heart from text characters, complete with matrix-style rain effects, particle systems, and "I love you" in 30 languages.

### ✨ Features

- **Matrix-style intro** - Rain effect that "decodes" the phrase "I love you"
- **Particle system** - Characters dissolve and fly into the heart shape
- **3D shaded heart** - Fully procedural 3D heart with dynamic lighting
- **Multilingual** - "I love you" in 30 languages scattered across the animation
- **Heartbeat effect** - Synchronized pulse with sonar rings
- **Rising hearts** - ASCII hearts float up at the end
- **Twinkling stars** - Procedural star field effect

### 🎥 Demo

Run the script to generate your own video and see the full animation in action!

### 🚀 Usage

#### Basic render
```bash
python heart_ascii.py out.mp4
```

#### Advanced options
```bash
# Keep code panel from original video (720x1280)
python heart_ascii.py out.mp4 --src heart.mp4

# Render specific frame range (useful for splitting long renders)
python heart_ascii.py out.mp4 --range 0 476

# Save PNG stills at specific timestamps
python heart_ascii.py --still 0.5 1.8 4 9 21
```

### 📦 Requirements

- Python 3.x
- numpy
- opencv-python
- Pillow
- ffmpeg (in PATH)

#### Install dependencies
```bash
pip install numpy opencv-python pillow
```

#### Fonts required
- DejaVu Sans Mono (+Bold)
- Inter ExtraBold (or falls back to DejaVu Sans Bold)

### 🎨 Technical Details

- **Resolution**: 720x704 (or 720x1280 with code panel)
- **Frame rate**: 60 FPS
- **Duration**: 23.8 seconds
- **Grid**: 120x64 character cells
- **Cell size**: 6x11 pixels
- **Languages**: English, Spanish, French, German, Italian, Turkish, Filipino, Chinese, Korean, Arabic, Bengali, Persian, Lithuanian, Esperanto, Albanian, Portuguese, Czech, Romanian, Greek, Hawaiian, Georgian, Polish, Latvian, Norwegian, Irish, Russian, Catalan, Basque, Afrikaans, Icelandic

### 🔧 How It Works

1. **0.0-0.9s** - Matrix rain decodes "I love you"
2. **1.5-2.4s** - Characters dissolve into particles
3. **2.1-6.3s** - Particles stream into heart shape, filling from tip upward
4. **6.3-18.8s** - 3D heart with orbiting light, heartbeat, multilingual text overlay
5. **18.8-23.8s** - Glow wave, rising ASCII hearts, twinkling stars

The heart shape is generated using the mathematical formula:
```
(x² + y² - 1)³ - x²y³ ≤ 0
```

### 📄 License

MIT License - Feel free to use and modify!

### ❤️ Made with Love

Created using pure Python, numpy, OpenCV, and lots of ❤️
