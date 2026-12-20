# AveFold Assignment

A responsive personal developer profile card for Vijay Rai, built with HTML, CSS, and vanilla JavaScript.

## Features

- **Profile card** with a circular initials avatar, professional title, and introduction.
- **Technical skills** displayed as badges for React Native, TypeScript, and Node.js.
- **Light and dark themes** with a sun and moon toggle, smooth transitions, and a preference saved in localStorage.
- **Social and developer links** to GitHub, LinkedIn, and LeetCode, each opening in a new tab.
- **Responsive layout** with spacing and wrapping for desktop, tablet, and mobile screens.
- **Accessible controls** with semantic headings, keyboard focus styles, descriptive labels, and reduced motion support.
- **No external dependencies** for rendering the page.

## Project files

```text
.
├── index.html  # Page markup, styles, and scripts
└── README.md   # Project overview and instructions
```

## Run locally

Open `index.html` in a browser.

To serve the page over HTTP, run the following command from the project directory
if Python 3 is installed.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Press `Ctrl+C` to stop the server.

## Customize

Edit the profile details, skill badges, and social URLs in `index.html`.
The embedded style block contains the theme colors and responsive rules.
