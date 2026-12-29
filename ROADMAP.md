# Roadmap

Planned improvements for [jstevenfm.com](https://jstevenfm.com). Nothing here has a date yet.

- [ ] **Compress the 3D avatar.** `public/models/avatar.glb` weighs 1.9 MB. Compressing it with Draco or Meshopt (`gltf-transform optimize`) could bring it down to an estimated 300–500 KB and improve loading on mobile.
- [ ] **Add a 1200×630 social sharing image.** `og:image` in `src/layouts/Layout.astro` points to the square avatar. A wide image would look better when the link is shared on LinkedIn or WhatsApp.
- [ ] **Make "Descargar CV" download the CV.** The button in `src/components/Hero.astro` only shows a "coming soon" message. Blocked until the CV PDF files are available.
