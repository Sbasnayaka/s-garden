# s-garden — Happy birthday Gorakee

A single-file, zero-build generative ASCII art web experience built with **PyScript (Python + NumPy)** and an **HTML5 `<canvas>`** render bridge, featuring a magical vintage midnight scene with glowing blood-red spider lilies (*Lycoris radiata*), a reflective pond, a distant farmhouse with a warm window light, a luminous moon with drifting clouds, twinkling & shooting stars, fireflies, and super-slow rain.

---

## Customizing the Birthday Message

1. Open `index.html` in any text editor.
2. Search for `<!-- EDIT BIRTHDAY MESSAGE HERE -->`.
3. Edit the paragraphs and signature inside `#note-card` between:
   ```html
   <!-- EDIT BIRTHDAY MESSAGE HERE -->
   ...
   <!-- END EDIT BIRTHDAY MESSAGE HERE -->
   ```
4. Save `index.html`.

---

## Deploying to GitHub Pages (`s-garden`)

1. Push this repository to GitHub under `https://github.com/Sbasnayaka/s-garden.git` (see commands below).
2. On GitHub, open your `s-garden` repository **Settings** → **Pages**.
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
4. Click **Save**. After ~1 minute, your site will be live at:
   `https://sbasnayaka.github.io/s-garden/`

---

## Local Preview

Because browsers restrict loading PyScript/WebAssembly modules over `file://`, preview locally using any static server:

```bash
python -m http.server 8000
# or
npx serve .
```

Then open `http://localhost:8000` in your browser.
