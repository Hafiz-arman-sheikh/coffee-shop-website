# Coffee Wala

A responsive, multi-page coffee shop website built with HTML, CSS, and JavaScript.

**[Live demo](https://coffeewalaai.netlify.app/)** (verified loading 2026-12-04) · **[Source code](https://github.com/Hafiz-arman-sheikh/coffee-shop-website)**

## What it includes

- Home, Machines, Packaging, and Contact pages
- Responsive navigation and layout
- Smooth scrolling and scroll animations
- Buy Now modal and front-end order form
- Contact form interface
- Meta descriptions and a favicon on every page

The forms are front-end interfaces. This repository does not claim payment processing or a production order backend.

## Tech

HTML5, CSS3, JavaScript, Git, and Netlify.

## Run locally

Clone the repository and open `index.html` in your browser:

```bash
git clone https://github.com/Hafiz-arman-sheikh/coffee-shop-website.git
cd coffee-shop-website
```

## Project files

| File or folder | Purpose |
| --- | --- |
| `index.html` | Main entry page |
| `machine.html` | Coffee machines page |
| `packaging.html` | Packaging page |
| `contact.html` | Contact page |
| `favicon.svg` | Site favicon |
| `styles.css` | Shared styling |
| `script.js` | Shared JavaScript |
| `assets/` | Site assets |

## Local preview and deployment

No package installation or build step is required. For a local HTTP preview, open the project folder in VS Code and use Live Server on `index.html`.

For a static host, publish the repository root containing `index.html`. Keep the HTML files, CSS, JavaScript, and `assets/` folder together so relative file paths continue to work.

## Known limitations

- The Buy Now / order and contact forms are front-end demos: submitting one shows a confirmation message but sends nothing anywhere. There is no payment processing or order backend.
- The contact page lists the phone/WhatsApp number as "To be confirmed" until the real business number is provided.
- `home.html` (a byte-identical duplicate of `index.html`, linked from no page) was removed on 2026-12-04; `index.html` is the homepage.
- `assets/coffee-hero.png.png` keeps its doubled file extension (cosmetic only — the file exists and the hero background loads; renaming it would need the image re-uploaded).

## Preview

![Coffee Wala screenshot](https://github.com/user-attachments/assets/4a037cca-13f8-4d3b-9b9b-0e20ad780098)

## Developer

[Hafiz Arman Sheikh](https://github.com/Hafiz-arman-sheikh)
