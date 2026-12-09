# ❤️ ASCII Heart Animation - "I Love You"

> Original project by [nam3surnam33uxui](https://github.com/nam3surnam33uxui/ascii-heart-animation) (MIT License). Rendered video: [`out.mp4`](out.mp4) — 23.8s, 60fps, 720x704, rendered from `heart_ascii.py`.

[English](#english) | [Русский](#russian)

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

---

<a name="russian"></a>
## 🇷🇺 Русский

Потрясающая процедурная ASCII-анимация, которая создаёт трёхмерное бьющееся сердце из текстовых символов, с эффектом дождя как в "Матрице", системой частиц и фразой "Я люблю тебя" на 30 языках.

### ✨ Особенности

- **Интро в стиле "Матрица"** - Эффект дождя, который "декодирует" фразу "I love you"
- **Система частиц** - Символы растворяются и летят в форму сердца
- **3D-сердце с тенями** - Полностью процедурное 3D-сердце с динамическим освещением
- **Многоязычность** - "Я люблю тебя" на 30 языках, рассыпанных по анимации
- **Эффект сердцебиения** - Синхронизированная пульсация с сонарными кольцами
- **Взлетающие сердца** - ASCII-сердечки всплывают вверх в конце
- **Мерцающие звёзды** - Процедурное звёздное поле

### 🎥 Демо

Запустите скрипт, чтобы сгенерировать своё видео и увидеть полную анимацию в действии!

### 🚀 Использование

#### Базовый рендер
```bash
python heart_ascii.py out.mp4
```

#### Расширенные опции
```bash
# Сохранить панель с кодом из оригинального видео (720x1280)
python heart_ascii.py out.mp4 --src heart.mp4

# Рендерить конкретный диапазон кадров (полезно для разделения длинных рендеров)
python heart_ascii.py out.mp4 --range 0 476

# Сохранить PNG-кадры в определённые моменты времени
python heart_ascii.py --still 0.5 1.8 4 9 21
```

### 📦 Требования

- Python 3.x
- numpy
- opencv-python
- Pillow
- ffmpeg (в PATH)

#### Установка зависимостей
```bash
pip install numpy opencv-python pillow
```

#### Необходимые шрифты
- DejaVu Sans Mono (+Bold)
- Inter ExtraBold (или откат на DejaVu Sans Bold)

### 🎨 Технические детали

- **Разрешение**: 720x704 (или 720x1280 с панелью кода)
- **Частота кадров**: 60 FPS
- **Длительность**: 23.8 секунд
- **Сетка**: 120x64 символьных ячеек
- **Размер ячейки**: 6x11 пикселей
- **Языки**: Английский, Испанский, Французский, Немецкий, Итальянский, Турецкий, Филиппинский, Китайский, Корейский, Арабский, Бенгальский, Персидский, Литовский, Эсперанто, Албанский, Португальский, Чешский, Румынский, Греческий, Гавайский, Грузинский, Польский, Латышский, Норвежский, Ирландский, Русский, Каталонский, Баскский, Африкаанс, Исландский

### 🔧 Как это работает

1. **0.0-0.9с** - Дождь в стиле "Матрица" декодирует "I love you"
2. **1.5-2.4с** - Символы растворяются в частицы
3. **2.1-6.3с** - Частицы стекаются в форму сердца, заполняя его снизу вверх
4. **6.3-18.8с** - 3D-сердце с вращающимся светом, сердцебиением, многоязычным текстом
5. **18.8-23.8с** - Волна свечения, взлетающие ASCII-сердца, мерцающие звёзды

Форма сердца генерируется с помощью математической формулы:
```
(x² + y² - 1)³ - x²y³ ≤ 0
```

### 📄 Лицензия

MIT License - используйте и изменяйте свободно!

### ❤️ Сделано с любовью

Создано с использованием чистого Python, numpy, OpenCV и большого количества ❤️

---

⭐ Если вам понравился этот проект, поставьте звезду! / If you like this project, give it a star!
