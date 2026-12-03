<h1 align="center">Product preview card component</h1>

<p align="center">
  <b>A perfume product card, built with HTML and CSS from a Frontend Mentor design.</b>
</p>

<p align="center">
  <img src="images/banner.png" alt="Product preview card on desktop and mobile" width="100%">
</p>

<p align="center">
  <a href="https://omaruevo.github.io/product-preview-card-component/"><b>Live demo</b></a> ·
  <a href="https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa">Challenge</a>
</p>

---

## Description

This is my solution to the [product preview card component challenge](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa) on Frontend Mentor.

The card shows a perfume with a category, name, short description, a sale price next to the old price, and an "Add to Cart" button. On desktop the photo sits to the left of the text. On mobile the photo goes on top and the card stacks.

## Features

- Built to the mobile (375px) and desktop (1440px) designs
- Switches to a different product photo on mobile and desktop with `<picture>`
- The button turns dark green on hover and when you tab to it with the keyboard
- Works on screens from 320px wide up to large monitors
- All colors and font sizes are CSS variables

## Built with

- HTML for the structure of the card
- CSS with variables, Grid and Flexbox, written mobile first (fonts: [Montserrat](https://fonts.google.com/specimen/Montserrat) and [Fraunces](https://fonts.google.com/specimen/Fraunces))

No frameworks or libraries are used.

## What I learned

The `<picture>` element lets the browser load a tall photo on desktop and a square one on mobile, so I didn't need any CSS tricks to swap images:

```html
<picture>
  <source media="(min-width: 40em)" srcset="./images/image-product-desktop.jpg">
  <img src="./images/image-product-mobile.jpg" alt="...">
</picture>
```

I also used `:focus-visible` so keyboard users get the same dark green button as mouse users, and put the old price in an `<s>` tag with hidden text that tells screen readers it's the original price.

## Project structure

```
product-preview-card-component/
├── index.html        # The card
├── css/
│   └── style.css     # Design and layout
├── images/           # Product photos, cart icon, favicon and the picture in this README
├── .gitignore
├── LICENSE
└── README.md
```

## Acknowledgments

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).

## License

This project is licensed under the [MIT License](LICENSE).
