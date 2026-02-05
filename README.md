# Montichello

A modern, responsive architecture studio website with interactive features.

## Features

- Hero carousel with vertical text rotation
- Responsive project showcase with alternating layouts
- News carousel with author profiles
- Interactive gallery with lightbox (zoom & thumbnails)
- Leaflet map integration
- Contact form with Formspree
- Mobile-friendly hamburger navigation

## Tech Stack

- HTML5, SCSS/CSS, JavaScript, jQuery
- [Slick Carousel](https://kenwheeler.github.io/slick/) - Carousels
- [lightGallery](https://www.lightgalleryjs.com/) - Image gallery
- [Leaflet](https://leafletjs.com/) - Interactive map
- Font Awesome - Icons
- Google Fonts (Montserrat, Open Sans, Source Sans 3)

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/margaret-hor/Montichello.git
   cd Montichello
   ```

2. Open `index.html` in your browser or use a local server

3. To modify SCSS:
   ```bash
   # Install SCSS compiler
   npm install -g sass
   
   # Watch for changes
   sass --watch styles/scss/main.scss:styles/scss/css/main.css
   ```

## Customization

**Colors**: Edit `styles/scss/abstracts/_variables.scss`

**Typography**: Modify `styles/scss/base/_typography.scss`

**Map Location**: Update coordinates in `javascript/main.js`:
```javascript
let map = L.map('map').setView([latitude, longitude], zoom);
```

**Contact Form**: Update Formspree ID in `index.html`:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Breakpoints**: Defined in `styles/scss/abstracts/_mixins.scss`
- Mobile: < 768px
- Tablet: 768px  
- Laptop: 1024px
- 4K: 2560px

## Author

**Marharyta Hordiiuk** - [@margaret-hor](https://github.com/margaret-hor)