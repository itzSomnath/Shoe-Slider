# Shoe Slider – Interactive Product Showcase

An interactive sneaker showcase with expanding colour panels.

**Live demo:** https://itzsomnath.github.io/Shoe-Slider/

## Overview

Three coloured panels each show a sneaker. Clicking a panel makes it the active one: it grows, its title gets bigger and the shoe tilts at an angle, while the previous panel goes back to normal.

## Features

- Click-to-activate product panels
- Animated shoe rotation and title scaling
- Store-style navigation bar

## How it works

Clicking a panel adds an `active` class and sets the shoe's width and `rotate(42deg)`; the previously selected panel is reset. CSS transitions animate both.

## Controls

Click any shoe panel.

## Built with

- HTML
- CSS
- JavaScript

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Shoe-Slider/
├── index.html
├── style.css
├── script.js
├── images/
└── README.md
```

## Credits

- A personal UI practice project, not affiliated with Nike. Shoe images belong to their respective owners.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
