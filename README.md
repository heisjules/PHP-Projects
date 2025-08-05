# Photography Portfolio Website

A modern, responsive photography portfolio website inspired by the design of lelaporta.com. This single-page application features smooth scrolling navigation, dynamic portfolio filtering, and elegant animations.

## Features

### 🎨 Design & Layout
- **Modern Design**: Clean, professional layout with elegant typography
- **Responsive**: Fully responsive design that works on all devices
- **Smooth Scrolling**: Seamless navigation between sections
- **Gradient Backgrounds**: Beautiful gradient effects throughout the site

### 📱 Navigation
- **Fixed Navigation Bar**: Sticky navigation with blur effect
- **Mobile Menu**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Animated scrolling to sections
- **Active States**: Visual feedback for current section

### 🖼️ Portfolio Section
- **Filterable Gallery**: Filter photos by category (All, Wedding, Portrait, Landscape, Event)
- **Hover Effects**: Elegant hover animations on portfolio items
- **Image Overlays**: Information overlays that appear on hover
- **Grid Layout**: Responsive grid that adapts to screen size

### ✨ Animations & Interactions
- **Fade-in Animations**: Elements animate in as you scroll
- **Parallax Effects**: Subtle parallax scrolling in hero section
- **Counter Animations**: Animated statistics in the about section
- **Hover Effects**: Interactive hover states throughout

### 📧 Contact Form
- **Form Validation**: Client-side validation for all fields
- **Email Validation**: Proper email format checking
- **Success Feedback**: User-friendly success messages
- **Responsive Design**: Form adapts to mobile devices

### 🎯 Sections
1. **Hero Section**: Eye-catching introduction with call-to-action buttons
2. **About Section**: Personal story with animated statistics
3. **Portfolio Section**: Filterable photo gallery
4. **Services Section**: Service offerings with icons
5. **Contact Section**: Contact form and information
6. **Footer**: Social links and additional information

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive functionality and animations
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family
- **Unsplash**: High-quality stock photos

## Getting Started

1. **Download the files**:
   - `index.html`
   - `styles.css`
   - `script.js`

2. **Open in browser**:
   - Simply open `index.html` in your web browser
   - No server required - works locally

3. **Customize**:
   - Replace images with your own photography
   - Update text content to match your brand
   - Modify colors in the CSS file
   - Add your contact information

## Customization Guide

### Changing Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #e74c3c;
    --secondary-color: #2c3e50;
    --gradient-primary: #667eea;
    --gradient-secondary: #764ba2;
}
```

### Adding Your Photos
Replace the Unsplash URLs in `index.html` with your own image URLs:
```html
<img src="your-image-url.jpg" alt="Your Description">
```

### Updating Content
- Change the photographer name in the navigation
- Update the about section with your story
- Modify service descriptions
- Update contact information

### Adding More Portfolio Items
Add new items to the portfolio grid:
```html
<div class="portfolio-item" data-category="your-category">
    <img src="your-image.jpg" alt="Description">
    <div class="portfolio-overlay">
        <h3>Title</h3>
        <p>Description</p>
    </div>
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Features

- **Lazy Loading**: Images load as they come into view
- **Optimized Animations**: Smooth 60fps animations
- **Responsive Images**: Images scale appropriately
- **Minimal Dependencies**: Only uses essential external resources

## License

This project is open source and available under the MIT License.

## Credits

- **Design Inspiration**: lelaporta.com
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Inter)
- **Images**: Unsplash (for demo purposes)

---

**Note**: This is a demo website. For production use, replace all placeholder content with your actual photography and information.