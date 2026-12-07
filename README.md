<h1 align="center">My CV Website</h1>

<p align="center">
  Personal résumé of <b>Nguyen Ba Uy</b> — a single-page website built with plain HTML &amp; CSS, hosted on GitHub Pages.
</p>

<p align="center">
  <a href="https://shuzukochan.github.io/My-CV-Website/"><img src="https://img.shields.io/badge/Live-View%20CV-2ea44f?logo=googlechrome&logoColor=white" alt="Live site"></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

<p align="center">
  <a href="https://shuzukochan.github.io/My-CV-Website/"><img src="docs/preview-2026.png" width="70%" alt="CV preview"></a>
</p>

## About

A clean, printable résumé page in a classic document style. It covers:

- **Contact** — location, email, GitHub and LinkedIn
- **Summary** — mechatronics engineer with embedded, IoT and PCB experience
- **Experience** — mechanical & electrical maintenance engineer
- **Education** — B.Eng. Mechatronics Engineering Technology, HCMC University of Technology and Education (2021–2025)
- **Skills** — embedded C/C++, ESP32, STM32, Linux drivers, KiCad PCB design, LoRaWAN, Home Assistant, Firebase, Android
- **Awards** — Siemens PLC automation competition, mechanical skills competition
- **Projects** — smart building system (LoRaWAN), Shuzuko Home app, photobooth controller boards, ID card OCR, DS1307 Linux driver
- **References**

## Features

- 📄 **Print-ready** — `@media print` lays the page out on a single **A4** sheet, so *Print → Save as PDF* gives a ready-to-send CV.
- 📱 **Responsive** — switches to full width on screens narrower than 768 px.
- ⚡ **No dependencies** — just `index.html` and `index.css`, no build step.
- 🌐 **GitHub Pages** — deployed straight from the repository, with optional custom domain via `CNAME`.

## Run locally

```bash
git clone https://github.com/Shuzukochan/My-CV-Website.git
cd My-CV-Website
```

Open `index.html` in any browser — that's it.

## Use it as a template

1. Fork the repository.
2. Edit your details in `index.html` (each section is a `<div class="section">` block) and the photo URL in the `heading` block.
3. Adjust fonts and colours in `index.css`.
4. Enable **Settings → Pages → Deploy from branch → `master`**. Replace or delete `CNAME` to use your own domain or the default `github.io` address.

## Project structure

```text
My-CV-Website/
├── index.html   # Résumé content
├── index.css    # Layout, print (A4) and mobile styles
├── LICENSE
└── docs/
    └── preview-2026.png
```

## License

Released under the [MIT License](LICENSE) · © 2024 Shuzukochan
