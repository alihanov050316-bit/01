# Berk kepilli hyzmat - Website

A professional information website for Berk kepilli hyzmat, an engineering and construction company specializing in energy facilities, metal structures, and oil/gas infrastructure restoration in Turkmenistan.

## Overview

This is a complete, responsive website for Berk kepilli hyzmat featuring company information, service offerings, project portfolio, and client contact capabilities.

## Company Information

**Company Name:** Berk kepilli hyzmat  
**Owner:** Alihanov Toyli  
**Location:** Balkanabat, Turkmenistan  
**Email:** bkh@sanly.tm  
**Phone:** +993 65 542458  

## Project Structure

```
DragonOil/
├── index.html          # Home page
├── about.html          # About company page
├── services.html       # Services offered (renamed from products)
├── projects.html       # Project portfolio  
├── contact.html        # Contact and inquiry form
├── css/
│   └── styles.css      # Main stylesheet
├── js/
│   └── script.js       # JavaScript functionality
├── images/             # Image assets (placeholder)
└── README.md          # This file
```

## Pages

### 1. **Home (index.html)**
- Company branding and mission statement
- Competitive advantages highlights
- Core services overview
- Experience statistics
- Call-to-action for quotes

### 2. **About (about.html)**
- Company history and background
- Mission and vision statements
- Core values (6 key principles)
- Leadership information - Alihanov Toyli
- Competitive strengths
- Areas of expertise

### 3. **Services (services.html)**
- 8 comprehensive service offerings:
  - Energy Facilities Construction
  - Metal Structures Production & Installation
  - Oil & Gas Infrastructure Restoration
  - Project Management & Engineering
  - Quality Control & Testing
  - Maintenance & Support Services
  - Feasibility & Consultation
  - Turnkey Solutions
- Project execution approach (6-step process)
- Service guarantee

### 4. **Projects (projects.html)**
- Project portfolio showcase
- Projects by category:
  - Energy Facilities (3 project types)
  - Metal Structures (3 project types)
  - Oil & Gas Infrastructure (3 project types)
- Key achievements
- Client testimonials
- Call-to-action

### 5. **Contact (contact.html)**
- Contact information (email, phone, location)
- Contact inquiry form with validation
- Company information
- Why choose us section
- FAQ section with 6 common questions

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Professional Styling**: Modern industrial color scheme (Blue, Black, Gold)
- **Navigation**: Easy-to-use header navigation
- **Contact Form**: Functional contact form with validation
- **Project Portfolio**: Showcase of completed work
- **SEO Friendly**: Proper semantic HTML structure
- **Accessibility**: Proper heading hierarchy and semantic markup
- **Performance**: Optimized CSS and minimal JavaScript

## Color Scheme

- **Primary Color**: #1e5f8e (Professional Blue) - Construction/Industrial
- **Secondary Color**: #1a1a1a (Black) - Professional background
- **Accent Color**: #f39c12 (Gold) - Highlights and CTAs
- **Light Background**: #f5f5f5 - Card backgrounds
- **Success Color**: #27ae60 - Checkmarks and confirmations
- **Text Color**: #333 (Dark) - Main text

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Responsive grid and flexbox layouts
- **JavaScript (Vanilla)**: Form handling and interactivity
- **No Dependencies**: Pure HTML/CSS/JS - no frameworks required

## Setup Instructions

1. Extract the DragonOil folder to your web server
2. Open `index.html` in a web browser
3. For local development, you can use:
   - Python: `python -m http.server 8000`
   - Node.js: `npx http-server`
   - Or any local server

## Services Offered

### Energy Facilities Construction
- Substation design and installation
- Thermal power plant construction
- Wind farm development and installation
- Electrical system integration

### Metal Structures
- Steel structure fabrication
- Industrial framework installation
- Bridge and span construction
- Heavy equipment support structures

### Oil & Gas Infrastructure
- Well rehabilitation and upgrade
- Assembly unit reconstruction
- Pipeline installation and repair
- Facility modernization

### Project Management
- Feasibility study development
- Engineering design and planning
- Construction management
- Commissioning and handover

## Customization

### Update Company Information
- Edit contact details in footer sections and contact page
- Update phone and email throughout the site
- Modify leadership information in about.html

### Change Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-color: #1e5f8e;
    --secondary-color: #1a1a1a;
    --accent-color: #f39c12;
    /* ... other colors */
}
```

### Add Images
Place image files in the `images/` folder and reference them in HTML:
```html
<img src="images/your-image.jpg" alt="Description">
```

### Add Projects
Add new project cards to projects.html by duplicating the `.project-card` structure:
```html
<div class="project-card">
    <div class="project-type">Category</div>
    <h4>Project Title</h4>
    <p>Project description</p>
    <div class="project-specs">
        <span>Status: Completed</span>
        <span>Project Type</span>
    </div>
</div>
```

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Minimal CSS (no unnecessary styles)
- Vanilla JavaScript (no library dependencies)
- Semantic HTML structure
- Mobile-first responsive design
- Optimized grid layouts

## Future Enhancements

Potential additions to expand the website:

- [ ] Image gallery for projects
- [ ] Video testimonials from clients
- [ ] Blog section for industry news and updates
- [ ] Online quote request system
- [ ] Live chat support
- [ ] Project timeline visualization
- [ ] Team member profiles
- [ ] Multilingual support (Turkmen/English/Russian)
- [ ] Social media integration
- [ ] Analytics tracking
- [ ] Certificate and accreditation display

## Contact Support

For inquiries or updates related to this website, please contact:

**Email:** bkh@sanly.tm  
**Phone:** +993 65 542458  
**Location:** Balkanabat, Turkmenistan

---

**Website Version**: 1.0  
**Last Updated**: March 21, 2026  
**Created for:** Berk kepilli hyzmat (Owner: Alihanov Toyli)
