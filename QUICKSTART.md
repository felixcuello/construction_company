# Quick Start Guide

## Welcome to Your Construction Company Website! 🏗️

Your website is now ready to view. Follow these simple steps to get started:

### 1. View Your Website

**Option A: Open in Browser**
- Simply double-click `index.html` or right-click and open with your browser
- Works with Chrome, Firefox, Safari, or Edge

**Option B: Use Live Server (Recommended for Development)**
```bash
# If you have Python installed:
python3 -m http.server 8000

# Then open in browser:
# http://localhost:8000
```

**Option C: Use VS Code Live Server**
- Install "Live Server" extension in VS Code
- Right-click on `index.html` and select "Open with Live Server"

### 2. Customize Your Content

#### Update Company Information
Edit `index.html` and replace:
- Company name and logo text
- Contact information (address, phone, email)
- Service descriptions
- About us content
- Testimonials

#### Change Colors
Edit `assets/css/style.css` at the top (lines 17-24):
```css
:root {
    --primary-color: #ff9800;    /* Main orange color */
    --secondary-color: #f57c00;  /* Darker orange */
    --dark-color: #1a1a1a;       /* Almost black */
    --light-color: #f5f5f5;      /* Light gray background */
}
```

#### Add Your Images

**Hero Slideshow Images:**
- The slideshow currently uses high-quality images from Unsplash
- To use your own: Update the URLs in `assets/css/style.css` (lines 258-269)

**Portfolio Images:**
- Currently using Unsplash images (already updated in HTML)
- To use your own: Replace image URLs in `index.html` portfolio section
- Recommended size: 800x600px

**Partner Logos:**
- Replace placeholder SVG files in `assets/img/partners/`
- Use PNG format with transparent backgrounds
- Recommended size: 200x80px

### 3. Features & Functionality

✅ **Fully Responsive** - Works on mobile, tablet, and desktop
✅ **Smooth Scrolling** - Navigation automatically scrolls to sections
✅ **Hero Slideshow** - 3 background images rotate automatically (5 seconds each)
✅ **Portfolio Filter** - Click buttons to filter by category
✅ **Animated Counters** - Stats animate when scrolled into view
✅ **Testimonial Slider** - Auto-rotates every 6 seconds
✅ **Contact Form** - Ready for backend integration
✅ **Mobile Menu** - Hamburger menu for mobile devices

### 4. Next Steps

#### Make it Your Own:
1. ✏️ Update all text content with your company information
2. 🎨 Change colors to match your brand
3. 📸 Replace placeholder images with your projects
4. 🔗 Update social media links in footer
5. 📧 Connect contact form to your email/backend

#### Deploy Your Website:
- **GitHub Pages** (Free): Push to GitHub and enable Pages
- **Netlify** (Free): Drag and drop your folder
- **Vercel** (Free): Connect your Git repository
- **Traditional Hosting**: Upload all files via FTP

### 5. Troubleshooting

**Images not showing?**
- Check file paths are correct
- Make sure images are in the right folders
- Hero slideshow uses online images (requires internet)

**JavaScript not working?**
- Open browser console (F12) to check for errors
- Make sure `main.js` file path is correct

**Mobile menu not working?**
- Clear browser cache
- Check that JavaScript is enabled

### 6. File Structure

```
construction_company/
├── index.html              # Main HTML file
├── README.md              # Project documentation
├── QUICKSTART.md          # This file
└── assets/
    ├── css/
    │   └── style.css      # All styles
    ├── js/
    │   └── main.js        # All JavaScript
    ├── img/
    │   ├── portfolio/     # Portfolio images
    │   ├── partners/      # Partner logos
    │   └── README.md      # Image guidelines
    └── icon/
        └── favicon.svg    # Website icon
```

### 7. Contact Form Setup

The contact form is ready but needs a backend to send emails. Options:

**A. Use Formspree (Easiest - Free tier available)**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**B. Use EmailJS (Free tier available)**
- Sign up at emailjs.com
- Follow their JavaScript integration guide

**C. Custom PHP Backend**
- Create a PHP script to handle form submissions
- Update the fetch URL in `main.js` (line 349)

### 8. Performance Tips

✅ Optimize images before uploading (use TinyPNG or ImageOptim)
✅ Consider using WebP format for better compression
✅ Enable Gzip compression on your server
✅ Use a CDN for faster loading worldwide

### Need Help?

- Check the main README.md for detailed information
- Visit the Font Awesome website for icon options
- Google Fonts for more font choices

---

**🎉 Congratulations! Your construction company website is ready to launch!**

Built with modern HTML5, CSS3, and JavaScript - No frameworks required!
