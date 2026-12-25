# ASCII Art Converter

<img src="docs/demo.gif" alt="ASCII Art Converter playing a video as ASCII, switching styles, and rendering a cat photo in Realism Mode" width="800" />

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-GUI-green?style=for-the-badge&logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red?style=for-the-badge&logo=opencv&logoColor=white)
![MoviePy](https://img.shields.io/badge/MoviePy-Video%20Editing-yellow?style=for-the-badge&logo=python&logoColor=black)

A high-performance Windows desktop application that transforms photos and videos into dynamic, customizable ASCII art. Built with Python, OpenCV, and PyQt6, it features a completely custom, multi-threaded rendering engine capable of playing and exporting high-definition ASCII videos in real-time.

---

## Video Demo

> **Watch the application in action:**  
> [*YouTube Video*](https://youtu.be/tBjQ3NsnQYQ)

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Krshs90/ASCIIConverter.git
   cd ASCIIConverter
   ```

2. **Create a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## How to Use

Simply launch the application to get started:

```bash
python main.py
```

- Click **Load Image/Video** to open a local file.
- Paste a YouTube link and click **Fetch** to stream video.
- Use the **Appearance Settings** panel to tweak the ASCII style, detail level, and colors.
- Hit **Export Video to MP4** to render and save the final video with audio intact!

---

