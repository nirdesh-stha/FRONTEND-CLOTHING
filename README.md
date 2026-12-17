# Shrestha Clothing

A frontend-based static website for a women's clothing store in Bhaktapur, Nepal. It showcases the store's collection, location and contact details in a clean, responsive layout, with no frameworks or build tools needed.

**Live demo:** https://nirdesh-stha.github.io/FRONTEND-CLOTHING/

## Features

- **Responsive design** that adapts to desktop, tablet (3-column grid) and mobile (2-column grid)
- **Category filter** for the product grid (All, Dresses, Tops, Kurtis, Sarees, Other) with an empty-state message
- **Mobile navigation drawer** with an animated hamburger icon and accessible `aria-expanded` / `aria-label` updates
- **Sticky header** with a blurred background and smooth-scroll anchor links
- **Hero section** with a storefront image and overlay intro panel
- **Product cards** with fade-in animation, hover lift and image zoom
- **Embedded Google Map** and a "Get Directions" button
- **Contact cards** for owner, phone, email, address and opening hours
- **Auto-updating footer year**
- **Accessibility touches:** semantic HTML, focus-visible outlines, alt text, lazy-loaded images and `prefers-reduced-motion` support
- **Easy theming** through CSS variables (colors, fonts, spacing, radius, motion)

## Tech Stack

| Technology | Used for |
| --- | --- |
| HTML5 | Semantic page structure |
| CSS3 | Layout (Grid and Flexbox), animations, CSS variables, media queries |
| JavaScript (vanilla) | Mobile menu, category filtering, footer year |
| Google Fonts | Cormorant Garamond (headings) and Jost (body text) |
| Google Maps Embed | Store location map |

## Project Structure

```
FRONTEND-CLOTHING/
├── index.html      # Page markup
├── style.css       # All styling and design tokens
├── script.js       # Interactivity
├── README.md
└── images/
    ├── logo.png
    ├── hero.jpg
    └── dress-1.jpg ... dress-8.jpg
```

## Getting Started

No installation is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/nirdesh-stha/FRONTEND-CLOTHING.git
   ```
2. Open the folder:
   ```bash
   cd FRONTEND-CLOTHING
   ```
3. Open `index.html` in your browser, or use the VS Code **Live Server** extension for auto-reload.

## Customization

**Add a product:** copy an `<article class="product-card">` block in `index.html`, then change the image, name, description and price. Set `data-category` to one of `dresses`, `tops`, `kurtis`, `sarees` or `other`.

**Add a new category:** add a button in the `.filter-bar` with a matching `data-filter` value, then use that same value as `data-category` on the products.

**Change the look:** edit the variables at the top of `style.css`:

```css
:root {
  --color-bg:  #FBF7F0;
  --color-tan: #B08A5F;
  --font-display: "Cormorant Garamond", serif;
  --font-body: "Jost", sans-serif;
}
```

**Update store details:** edit the address, phone, email, opening hours, map embed URL and social links in `index.html`. Look for the `REPLACE` comments.

## Deployment

The site is hosted on GitHub Pages:

1. Go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.

## What I Learned

- Building a responsive layout with CSS Grid, Flexbox and media queries
- Organizing styles with CSS variables
- Manipulating the DOM with vanilla JavaScript (filtering, toggling classes, ARIA attributes)
- Writing accessible, semantic HTML
- Deploying a static site with GitHub Pages

## Future Improvements

- Working shopping cart and "View Details" product modal
- Search and price sorting
- Contact form with a backend or a service like Formspree
- Dark mode toggle
- Image optimization (WebP)

## Author

**Narayan Shrestha**
- GitHub: [@nirdesh-stha](https://github.com/nirdesh-stha)
- LinkedIn: [narayan-shrestha-it](https://www.linkedin.com/in/narayan-shrestha-it/)

## License

This project is for learning and portfolio purposes. Product images and store details belong to Shrestha Clothing.
