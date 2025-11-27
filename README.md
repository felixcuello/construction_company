# Construction Company Website

A modern, responsive construction company website built with HTML5, CSS3, and vanilla JavaScript.

## Features

- **Responsive Design**: Works seamlessly on all devices (desktop, tablet, mobile)
- **One-Page Layout**: Smooth scrolling navigation between sections
- **Hero Slideshow**: Automatic background slideshow with animated text
- **Portfolio Filter**: Filter projects by category (Commercial, Residential, Industrial)
- **Testimonials Slider**: Rotating client testimonials
- **Contact Form**: Functional contact form with validation
- **Animated Counters**: Stats counter animation on scroll
- **Modern UI**: Clean and professional design with smooth animations

## Sections

1. **Hero Section**: Full-screen slideshow with call-to-action buttons
2. **About Section**: Company information and statistics
3. **Services Section**: 6 core services with icons
4. **Portfolio Section**: Project gallery with filtering
5. **Features Section**: Why choose us highlights
6. **Testimonials Section**: Client reviews carousel
7. **Contact Section**: Contact information and form
8. **Partners Section**: Partner/client logos
9. **Footer**: Links, newsletter signup, and social media

## Technologies Used

- HTML5
- CSS3 (Custom Grid & Flexbox)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Roboto & Oswald)

## File Structure

```
construction_company/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   ├── img/
│   │   ├── slider/
│   │   ├── services/
│   │   ├── portfolio/
│   │   ├── partners/
│   │   └── icon/
│   └── fonts/
└── README.md
```

## Setup & Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. No build process or dependencies required!

## Customization

### Colors
Edit the CSS variables in `assets/css/style.css`:
```css
:root {
    --primary-color: #ff9800;
    --secondary-color: #f57c00;
    --dark-color: #1a1a1a;
    /* ... */
}
```

### Content
- Update text content directly in `index.html`
- Replace placeholder images in the `assets/img/` folders
- Modify company information in the contact section

### Images
The website uses Unsplash images for the hero slideshow. To use your own images:
1. Add images to `assets/img/slider/`
2. Update the background-image URLs in `style.css` under `.hero-slideshow .slide`

## Features in Detail

### Smooth Scrolling
Navigation links automatically scroll to their corresponding sections with smooth animation.

### Mobile Menu
Responsive hamburger menu for mobile devices with slide-in navigation.

### Portfolio Filtering
Click filter buttons to show/hide portfolio items by category.

### Form Handling
The contact form includes basic validation. To make it functional:
- Uncomment the AJAX code in `main.js`
- Create a backend endpoint to process form submissions
- Update the endpoint URL in the fetch request

### Counter Animation
Statistics counters animate when scrolled into view using Intersection Observer API.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized CSS with minimal dependencies
- Vanilla JavaScript (no jQuery or heavy frameworks)
- Lazy loading for images
- Throttled scroll events for better performance

## License

This project is free to use for personal and commercial projects.

## Credits

- Design inspired by modern construction company websites
- Icons: Font Awesome
- Fonts: Google Fonts
- Images: Unsplash (for demo purposes)

## Support

For questions or issues, please contact: info@constructionco.com

---

Built with ❤️ for Construction Companies
