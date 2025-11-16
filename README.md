# Blog Preview Card Component

A responsive blog preview card component built with HTML and CSS, featuring a clean design with proper typography and layout.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Design Specifications](#design-specifications)
- [File Structure](#file-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Customization](#customization)
- [Browser Support](#browser-support)
- [License](#license)

## 🎯 Overview

This project implements a modern blog preview card component that displays:
- Blog category tag
- Publication date
- Article title
- Article description
- Author information with avatar

The component is fully responsive and follows modern web design principles.

## ✨ Features

- **Responsive Design**: Works seamlessly on mobile (375px) and desktop (1440px)
- **Modern Typography**: Uses Google Fonts (Figtree) with proper font weights
- **Color Scheme**: Implements the specified color palette
- **Interactive Elements**: Hover effects on the title
- **Clean Layout**: Proper spacing and alignment
- **Accessibility**: Semantic HTML structure

## 🎨 Design Specifications

### Layout
- **Mobile**: 375px
- **Desktop**: 1440px

### Colors
- **Primary Yellow**: `hsl(47, 88%, 63%)`
- **White**: `hsl(0, 0%, 100%)`
- **Gray 500**: `hsl(0, 0%, 42%)`
- **Gray 950**: `hsl(0, 0%, 7%)`

### Typography
- **Font Family**: Figtree (Google Fonts)
- **Font Weights**: 500, 800
- **Base Font Size**: 16px

### Component Structure
```
Blog Preview Card
├── Blog Image
├── Category Tag (Learning)
├── Publication Date
├── Article Title
├── Article Description
└── Author Section
    ├── Avatar
    └── Name (Greg Hooper)
```

## 📁 File Structure

```
blog-preview-card/
│
├── index.html              # Main HTML file
├── assets/
│   ├── images/
│   │   ├── illustration-article.svg
│   │   └── image-avatar.webp
│   └── css/
│       └── style.css       # Optional separate CSS file
└── README.md
```

## 🚀 Installation

1. **Clone or Download** the project files
2. **Navigate** to the project directory
3. **Open** `index.html` in your web browser

### Quick Start
Simply copy the HTML code and paste it into your project, or use the provided file structure.

## 💻 Usage

### Basic Implementation
```html
<div class="card">
    <img src="assets/images/illustration-article.svg" alt="Blog illustration" class="card-image">
    <div class="card-tag">Learning</div>
    <p class="card-date">Published 21 Dec 2023</p>
    <h1 class="card-title">HTML & CSS foundations</h1>
    <p class="card-text">These languages are the backbone of every website...</p>
    <div class="author">
        <img src="assets/images/image-avatar.webp" alt="Greg Hooper's avatar" class="author-avatar">
        <span class="author-name">Greg Hooper</span>
    </div>
</div>
```

### Required Dependencies
- Google Fonts (Figtree) - automatically loaded via CDN
- No additional frameworks required

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🔧 Development Notes

### CSS Methodology
- Uses CSS Custom Properties for maintainability
- Mobile-first responsive approach
- Flexbox for layout
- CSS transitions for smooth interactions

### Accessibility Features
- Semantic HTML elements
- Proper alt text for images
- Sufficient color contrast
- Focus states for interactive elements

### Performance
- Minimal dependencies
- Optimized CSS
- Efficient image handling

---

**Challenge by** [Frontend Mentor](https://www.frontendmentor.io?ref=challenge)  
**Coded by** [Keshii Ndugi](https://github.com/yourusername)