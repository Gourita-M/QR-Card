# Mouad Gourita - Digital Identity Page

A responsive personal landing page for Mouad Gourita, Full Stack Developer. The page combines a profile pass, direct contact links, downloadable CV files, and a short professional introduction.

## Overview

The page includes:

- A profile and availability card
- A working **Save Contact** button that downloads a `.vcf` contact file
- English and French CV download buttons
- Direct links for GitHub, LinkedIn, WhatsApp, phone, email, and Instagram
- An **About Me** section
- A **Tech Stack** section
- Responsive layouts for mobile, tablet, and desktop
- Dark glass-style surfaces, hover states, and entrance animations
- Reduced-motion support

## Project Files

```text
.
├── index.html
├── README.md
├── assets/
│   └── mouad-gourita-profile.jpg
└── CV/
    ├── Mouad Gourita En.pdf
    └── Mouad Gourita Fr.pdf
```

### Main Files

- `index.html` - Complete page markup, styles, configuration, and interactions
- `assets/mouad-gourita-profile.jpg` - Profile photo extracted from the CV
- `CV/Mouad Gourita En.pdf` - English CV
- `CV/Mouad Gourita Fr.pdf` - French CV

## Contact and Social Links

| Service | Destination |
| --- | --- |
| GitHub | https://github.com/Gourita-M |
| LinkedIn | https://www.linkedin.com/in/mouad-gourita/ |
| WhatsApp | `+212 648 686 699` |
| Phone | `+212 648 686 699` |
| Email | mouad.gourita@gmail.com |
| Instagram | https://www.instagram.com/mouad.gourita |

## Technology Stack

- HTML5
- Tailwind CSS via CDN
- Vanilla JavaScript
- Google Fonts
- Material Symbols
- Static PDF and image assets

The page has no build step or framework dependency.

## Local Preview

From this directory, start a local server:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:4173/
```

The page can also be opened directly as `index.html`, although a local server is recommended for reliable PDF downloads and relative asset loading.

## Customization

To update personal information, edit the corresponding text and URLs in `index.html`.

To replace the profile picture:

1. Add the replacement image inside `assets/`.
2. Update the `img src` in the avatar section of `index.html`.

To replace the CVs:

1. Add or overwrite the PDF files inside `CV/`.
2. Keep the existing filenames, or update the `href` and `download` values for both CV buttons.
