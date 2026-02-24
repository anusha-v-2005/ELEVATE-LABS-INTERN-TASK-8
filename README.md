# Responsive Blog Layout - Bootstrap 5

A responsive blog layout built using Bootstrap 5 CDN only. No npm or local Bootstrap files required.

## Features

- **Responsive Navbar**
  - Brand name with icon
  - 3 navigation links (Home, About, Contact)
  - Collapses into hamburger menu on mobile devices

- **Blog Cards Grid**
  - 6 blog post cards
  - Each card includes: Image, Title, Description, "Read More" button
  - Responsive grid layout:
    - Desktop (≥992px): 3 cards per row
    - Tablet (≥768px): 2 cards per row
    - Mobile (<768px): 1 card per row

- **Footer**
  - Social media icons (Facebook, Twitter, Instagram, LinkedIn, GitHub)
  - Centered copyright text
  - Dark theme

## Bootstrap Components Used

- Navbar (navbar, navbar-expand-lg, navbar-dark)
- Container
- Grid System (row, col-12, col-md-6, col-lg-4)
- Cards (card, card-img-top, card-body, card-title, card-text)
- Buttons (btn, btn-primary)
- Utility Classes (bg-dark, text-light, shadow, rounded, mb-*, mt-*, py-*, etc.)

## How to Use

1. Simply open `index.html` in any web browser
2. No build process or installation required
3. Bootstrap 5 and Font Awesome are loaded via CDN

## File Structure

```
.
├── index.html    # Main HTML file with Bootstrap 5 layout
├── README.md     # This readme file
└── PLAN.md       # Implementation plan
```

## Technologies

- HTML5
- Bootstrap 5.3.0 (via CDN)
- Font Awesome 6.4.0 (via CDN)
- Minimal custom CSS for hover effects

## Browser Support

Works on all modern browsers that support Bootstrap 5:
- Chrome
- Firefox
- Safari
- Edge

## License

MIT License - Feel free to use for personal or commercial projects.
