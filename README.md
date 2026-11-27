# ICEMAN AI CREATIVE STUDIO
☣️😎🚫🖥️☠️🦠FUCK YOU 🤣😭
Single-file HTML creative studio with embedded cyber artwork assets and a Flask/Gemini backend.

## Render deployment
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn server:app`
- Environment variables:
  - `GEMINI_API_KEY` = your private Gemini API key
  - `GEMINI_MODEL` = a model available to your Google AI Studio project (default `gemini-2.5-flash`)

Never put the API key in `public/index.html`.

## Included frontend features
- Cyber/Kali-inspired interface and animated Matrix-style background
- 10 embedded, selectable high-resolution cyber background textures
- Image upload, canvas drawing, eraser, undo and PNG export
- Text styling: size, color, font, alignment, neon/shadow/outline/chrome effect, rotation and opacity
- Canvas resize, gradient backgrounds, frames, circles and grid
- Project JSON save/restore
- Gemini text and uploaded-image understanding through the backend

## Important limitations
This build provides a working canvas editor and multimodal assistant request path. It does not yet provide native AI image generation, full professional layer compositing, 3D mesh generation, or machine-code compilation. Those require additional image-generation/model services and safe processing infrastructure. The AI endpoint currently returns Gemini text/image analysis, not a generated image file.
