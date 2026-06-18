# One Wish Willow™ — The Original Novelty Wish Stick

> *"One stick. One spark. One wish. Zero consequences."* (Disclaimer: Zero is a trademark of TABI Cat Curiosities. Actual consequences may vary.)

Welcome to the official digital hub of **One Wish Willow™**! Inspired by the vintage novelty wish stick featured in the movie *Obsession*, this website is a theatrical, slightly menacing, and highly interactive 1950s-style product landing page.

It is built as a single, self-contained, production-ready HTML file with procedural sound synthesis and animations.

## 🎨 Visual Aesthetics & Design System

- **Harmonious Retro Palette**: Deep Crimson `#8B1A1A`, Light Red `#B22222`, Cream `#F5F0E8`, Warm Beige `#EDE8DA`, and gold accents.
- **Printed Carnival Texture**: Integrated self-contained high-quality organic grain/noise SVG filter overlay.
- **Waving Banner Ribbons**: Custom hand-drawn waving ribbon headers built entirely with inline SVG curves and SVG `<textPath>` centering.
- **Magic Charms & Brand Triangle**: Features floating magical symbols (witch's hat, hourglass, spiral, hearts) and the official brand triangle logo.

## ⚡ Interactive Features

- **Procedural Sound Engine (Web Audio API)**:
  - **The Gramophone**: Play a looping, vintage music box style melody synthesized entirely via triangle wave oscillators.
  - **The Snap (Crack)**: Real-time white noise generator with an exponential decay volume envelope, triggered on snapping the stick.
- **Snapping Wish Stick**: Two custom SVG wood-grain sticks that realistically crack and bend apart (left piece tilts downwards-left, right piece moves right) showing a `CRACK` announcement. 
- **The Practice Willow™**: Write your deepest desire in the Mail-In Wish Form, snap the stick, and receive a customized response stamp (complete with keyword triggers for romantic, financial, or greed-based desires).
- **Testimonial CRT Monitor Modal**: Testimonials designed like vertical phone videos. Clicking a card opens a vintage CRT terminal monitor popup with green scanlines and a signal chime.
- **Accordion FAQs**: Collapsible FAQs utilizing native `<details>` and `<summary>` tags with animated indicator triangles.
- **Urgency Stock Counter**: A stock counter starting at a random value (7 to 23) that decrements every 45 seconds to create artificial carnival demand.

## 🚀 How to Run Locally

Since this project is completely self-contained, you don't need any complex frameworks or dependency managers!

1. Clone or download `one-wish-willow.html`.
2. Open it directly in your browser of choice.
3. *Optional*: For full audio capabilities on some modern browsers, serve the file using a simple local server:
   ```bash
   python3 -m http.server 8080
   ```
   Then open `http://localhost:8080/one-wish-willow.html` in your browser.

## 📜 Warnings & Legal Fine Print

- Single-use only. Grants one wish.
- Wishes are interpreted literally. Exact wording is binding. Willow is cruel with ambiguity.
- TABI Cat Curiosities accepts zero liability for wish misinterpretations or general buyer's remorse.

---
*Developed by TABI Cat Curiosities. All Wishes Reserved.*
