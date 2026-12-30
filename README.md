# EduBoard Studio

**EduBoard Studio** is a fast, offline-first interactive teaching, geometry, and STEM whiteboard built for live classrooms, hybrid teaching, and lesson recording.

<img src="docs/eduboard.png" alt="EduBoard Studio Logo" width="110" />

---

## Key Highlights

* **Interactive Classroom Instruments**: On-canvas **Ruler**, **Set Square (45°/60°)**, **Protractor**, **Compass**, **Timer / Stopwatch**, **Screen Curtain / Spotlight**, and **Dice / Random Student Picker** with snap-to-edge drawing.
* **Rich Vector Canvas & Smart Ink**:
  * Pressure-sensitive **Pen**, **Qalam Calligraphy**, **Highlighter**, **Object Eraser**, and **Freehand Ink-Only Partial Eraser**.
  * Geometric shapes, fillable **Freeform Closed Shapes**, **Cartesian Coordinate Axes**, and **Excel-style Multi-Cell Tables**.
  * **Night Blackboard Mode** & multilingual UI (**English**, **Français**, **العربية** with full RTL support).
* **11 Modular Subject Add-on Packs (`ServiceLoader` SPI)**:
  * Mathematics & Function Grapher, Physics, Chemistry, Biology, Computer Science, Geography & Interactive Maps, Languages, Economics, Music & Arts, LaTeX Equations, Technical Drawing & CAD, and **Zero-Cloud Phone-to-Board QR Camera Transfer**.
* **Lessons, PDFs & MP4 Recording**:
  * Native `.edub` multi-slide lesson files, **PDF Import & Export**, **SVG / PNG Export**, and built-in **MP4 Video + Microphone Recording** with optional **Teacher Picture-in-Picture Webcam Bubble**.

---

## Documentation

* [**Getting Started Guide**](docs/GETTING_STARTED.md) — Classroom tour, tools, video recording, and keyboard shortcuts.
* [**Plugin Developer Guide**](docs/PLUGIN_GUIDE.md) — Build and hot-load custom `.jar` add-on packs.

---

## Building from Source (Java 25 + Maven)

```bash
# Build cross-platform fat JAR (default)
mvn clean package

# Build lightweight Windows-only fat JAR (~75 MB instead of ~350 MB)
mvn clean package -Pwin

# Build native Windows installer (.exe) via jpackage
mvn clean package -Pwin,win-installer
```

---

## Contact & Support

* **Email**: `eduboard.studio@gmail.com`
* **Releases & Updates**: [GitHub Releases](https://github.com)
