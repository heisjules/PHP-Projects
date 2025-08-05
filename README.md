# Photography Portfolio Website

A modern, responsive photography portfolio website built with HTML, CSS, and JavaScript. Features a clean design with dynamic animations and interactive elements.

## Features

### 🎨 Design
- **Modern & Clean**: Minimalist design with beautiful gradients and animations
- **Responsive**: Fully responsive design that works on all devices
- **Dynamic**: Smooth animations and interactive elements
- **Professional**: Clean typography and spacing

### 🚀 Functionality
- **Interactive Gallery**: Filter photos by category (Nature, Portrait, Street, Architecture)
- **Smooth Scrolling**: Navigation with smooth scroll to sections
- **Mobile Menu**: Hamburger menu for mobile devices
- **Contact Form**: Functional contact form with validation
- **Image Modal**: Click on gallery images to view them in a modal
- **Progress Bar**: Visual scroll progress indicator
- **Parallax Effects**: Subtle parallax scrolling effects

### 📱 Responsive Features
- Mobile-first design approach
- Adaptive navigation menu
- Responsive image grid
- Touch-friendly interactions

## File Structure

```
photography-portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Customization Guide

### 1. Personal Information
Update the following sections in `index.html`:

**Hero Section:**
```html
<h1 class="hero-title">Your Name</h1>
<p class="hero-subtitle">Your Photography Tagline</p>
```

**About Section:**
```html
<p>Your personal description and experience...</p>
```

**Contact Information:**
```html
<p>your.email@example.com</p>
<p>+1 (555) 123-4567</p>
<p>Your Location</p>
```

### 2. Gallery Images
Replace the Unsplash image URLs with your own photos:

```html
<img src="path/to/your/image.jpg" alt="Description">
```

**Image Categories:**
- `data-category="nature"` - Nature photography
- `data-category="portrait"` - Portrait photography
- `data-category="street"` - Street photography
- `data-category="architecture"` - Architecture photography

### 3. Skills Section
Update the skill bars in the About section:

```html
<div class="skill">
    <span class="skill-name">Your Skill</span>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 85%"></div>
    </div>
</div>
```

### 4. Colors and Styling
Modify the color scheme in `styles.css`:

**Primary Colors:**
```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2c3e50;
    --accent-color: #2980b9;
}
```

**Gradient Backgrounds:**
```css
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### 5. Social Media Links
Update the social media links in the footer:

```html
<div class="social-links">
    <a href="your-instagram-url"><i class="fab fa-instagram"></i></a>
    <a href="your-facebook-url"><i class="fab fa-facebook"></i></a>
    <a href="your-twitter-url"><i class="fab fa-twitter"></i></a>
    <a href="your-linkedin-url"><i class="fab fa-linkedin"></i></a>
</div>
```

## How to Use

### 1. Local Development
1. Download all files to a folder
2. Open `index.html` in your web browser
3. The website will work immediately

### 2. Web Hosting
1. Upload all files to your web hosting provider
2. Ensure the file structure remains the same
3. Your website will be live at your domain

### 3. Custom Domain
- Point your domain to your hosting provider
- Update any absolute URLs in the code if needed

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Performance Features

- **Optimized Images**: Uses optimized image URLs
- **Smooth Animations**: Hardware-accelerated CSS animations
- **Lazy Loading**: Images load as needed
- **Minimal Dependencies**: Only uses Font Awesome for icons

## SEO Optimization

The website includes:
- Semantic HTML structure
- Meta tags for social sharing
- Alt text for images
- Clean URL structure
- Fast loading times

## Adding New Features

### New Gallery Categories
1. Add a new filter button:
```html
<button class="filter-btn" data-filter="newcategory">New Category</button>
```

2. Add gallery items with the new category:
```html
<div class="gallery-item" data-category="newcategory">
    <img src="image.jpg" alt="Description">
    <div class="gallery-overlay">
        <h3>Title</h3>
        <p>Description</p>
    </div>
</div>
```

### Custom Animations
Add new CSS animations in `styles.css`:

```css
@keyframes yourAnimation {
    from {
        /* starting state */
    }
    to {
        /* ending state */
    }
}
```

## Troubleshooting

### Images Not Loading
- Check image URLs are correct
- Ensure images are in the correct format (JPG, PNG, WebP)
- Verify file permissions on your server

### Mobile Menu Not Working
- Ensure JavaScript is enabled
- Check for console errors
- Verify all CSS classes are present

### Contact Form Issues
- The form currently shows a success message
- To make it functional, add backend processing
- Consider using services like Formspree or Netlify Forms

## License

This project is open source and available under the MIT License.

## Support

For questions or customization help, please refer to the code comments or create an issue in the repository.

---

**Enjoy your new photography portfolio website!** 📸✨