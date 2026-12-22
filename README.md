# NFT Preview Card Component

A single dark-themed NFT card built for the
[Frontend Mentor](https://www.frontendmentor.io?ref=challenge)
"NFT preview card component" challenge. It shows the fictional
"Equilibrium #3429" collectible with its price, time remaining, and creator.

## What it does

- Card image (`images/image-equilibrium.jpg`) with a cyan overlay and eye icon
  that fades in on hover (`opacity` transition).
- Title and creator name turn cyan with a pointer cursor on hover.
- Price row: `0.041ETH` with an Ethereum icon opposite "3 days left" with a clock icon.
- Creator row: avatar image plus "Creation of Jules Wyvern", separated by a rule.
- No JavaScript — every interaction is a CSS `:hover` state.

## Layout flow

```mermaid
flowchart TD
    A[main] --> B[Card container]
    B --> C[Image + hover overlay]
    B --> D[Title: Equilibrium #3429]
    B --> E[Description]
    B --> F[Flex row: price / time left]
    B --> G[Rule]
    B --> H[Flex row: avatar / creator]
```

## Tech stack

- HTML5
- CSS3: custom properties for the whole palette (`--Cyan`, `--Soft-blue`,
  dark-blue backgrounds), flexbox rows with `space-between`, absolute-positioned overlay
- [Outfit](https://fonts.google.com/specimen/Outfit) font loaded from Google Fonts
- Colour/typography tokens documented in `style-guide.md`

## Responsive behaviour

- Card is capped at `18.75em` and centred with auto inline margins.
- At `max-width: 30em` the card shrinks to `75%` width.

## Project structure

```text
.
├── index.html          # card markup
├── style.css           # palette variables, layout, hover states
├── style-guide.md      # challenge colours and typography
├── images/             # artwork, avatar, icons, favicon
├── README-template.md  # original Frontend Mentor template
└── README.md
```

## How to run

No build step or dependencies (an internet connection is needed for the Google Font).

```bash
# Option 1: open the file directly
open index.html        # macOS; use xdg-open on Linux / start on Windows

# Option 2: serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What I practised

- Defining a design-token palette as CSS custom properties in `:root`.
- Layering a hover overlay over an image with `position: relative/absolute`.
- Aligning two-sided metadata rows with flexbox `justify-content: space-between`.
- BEM-style class names such as `main__container__flex`.

## Notes

- All content is static sample data from the challenge design; nothing is fetched.
- Hover states are pointer-only — there are no focus styles for keyboard users yet.

## Attribution

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge). Coded by Lupo Oluwatobi.
The NFT preview card design, copy, and starter assets come from that challenge; the HTML/CSS in this repo is my solution.
