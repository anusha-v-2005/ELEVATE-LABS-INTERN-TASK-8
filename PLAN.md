# Plan: Responsive Blog Layout Using Bootstrap 5 CDN

## Task Overview
Create a responsive blog layout using Bootstrap 5 CDN with:
- Responsive navbar with hamburger menu
- 6 blog cards with images, titles, descriptions, and buttons
- Bootstrap grid system (3 desktop, 2 tablet, 1 mobile)
- Footer with social media icons

## Implementation Plan

### 1. HTML Structure (index.html)
- [x] Add Bootstrap 5 CDN links (CSS in head, JS bundle at end of body)
- [x] Add Font Awesome CDN for social icons

### 2. Navbar Component
- [x] Use Bootstrap navbar component
- [x] Add brand name
- [x] Add 3 navigation links
- [x] Add navbar-toggler for mobile hamburger menu

### 3. Main Content Area
- [x] Use Bootstrap container
- [x] Use Bootstrap grid system (row)
- [x] Create 6 blog cards using Bootstrap card component
- [x] Grid: col-12 (mobile), col-md-6 (tablet), col-lg-4 (desktop)
- [x] Each card: Image, Title, Description, "Read More" button

### 4. Footer Component
- [x] Use bg-dark and text-light utility classes
- [x] Add social media icons using Font Awesome
- [x] Center-align text

### 5. Custom CSS
- [x] Minimal custom CSS for specific styling needs
- [x] Use Bootstrap utility classes wherever possible

## Bootstrap Components Used
- Navbar (navbar, navbar-expand-lg, navbar-dark)
- Container
- Grid (row, col-12, col-md-6, col-lg-4)
- Cards (card, card-img-top, card-body, card-title, card-text)
- Buttons (btn, btn-primary)
- Utility classes (bg-dark, text-light, shadow, rounded, mb-3, mt-3, py-4, etc.)

## Output
- Single index.html file with all requirements met
