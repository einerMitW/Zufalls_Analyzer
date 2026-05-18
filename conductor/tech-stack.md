# Tech Stack: Zufalls-Analysator

## Frontend
- **Language**: **Vanilla JavaScript (ES6+)**. No frameworks (React/Vue/etc.) to keep it simple and fast.
- **Styling**: **Plain CSS3**. Managed within a single `<style>` tag or a separate file, using Flexbox/Grid for layout.
- **Structure**: Semantic HTML5.

## Backend / Environment
- **Development**: **Node.js** for local preview (e.g., using `live-server` or a simple Express script) if needed, but primarily browser-native.
- **Randomness**: `crypto.getRandomValues()` for the 40-bit string generator.

## Deployment & Packaging
- **Format**: **Single HTML File** (or HTML/JS/CSS trio).
- **Goal**: Zero-dependency, lightweight, and easy to prototype.
