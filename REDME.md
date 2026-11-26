# Student Accommodation Website

**Course:** DCOMP 204 Web Design, Assignment 2: HTML, CSS & Responsive Website
**Student:** Ibrahim Orda Bangura (ID: 905006301)
**University:** Limkokwing University of Creative Technology, Sierra Leone
**Examiner:** Amadu Kamara

**Live website:** https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
**GitHub repository:** https://github.com/YOUR-USERNAME/YOUR-REPO-NAME

## About the Project

A responsive multi-page website that helps students in Freetown find safe and affordable accommodation near the university. Visitors can browse rooms, filter by location, type, price and facilities, learn about the platform, contact the team, and send a booking request.

This website was built by converting my Assignment 1 design into a real website using HTML and CSS.

## Pages (5)

1. **Home:** hero section, search panel, popular accommodation, and how it works
2. **About Us:** our story, mission, and values
3. **Accommodation:** filter form and room listings (Single Room, Shared Room, Self-Contained Room, Student Hostel)
4. **Contact Us:** contact form, address, phone, email, opening hours, and social links
5. **Accommodation Details & Booking:** room details, facilities, landlord contact, and booking summary

## Responsive Design

The website works on mobile, tablet and desktop:

- Mobile: single column layout with a hamburger menu
- Tablet (640px and above): two-column layouts
- Desktop (960px and above): full navigation bar and multi-column layouts

## Technologies Used

- HTML5 (semantic elements)
- CSS3 (custom properties, Flexbox, Grid, media queries)
- Google Fonts (Bricolage Grotesque and Public Sans)
- A small piece of JavaScript that closes the mobile menu after a link is tapped

## Features

- Mobile-first responsive layout
- Pure CSS page switching using `:target`
- Sticky header with active-page highlight
- Accessible markup: labelled form fields, image alt text, visible focus outlines, reduced-motion support
- Placeholder graphics display if an image fails to load

## Project Structure

```
project-folder/
├── index.html
├── README.md
└── images/
    ├── hero-building.jpeg
    ├── about-building.jpeg
    ├── room-single.jpeg
    ├── room-shere.jpeg
    ├── room-self-contained.jpeg
    └── student-hostel.jpeg
```

## How to Run

1. Download or clone this repository.
2. Keep the `images` folder in the same folder as `index.html`.
3. Double-click `index.html` to open it in a web browser (Chrome, Edge or Firefox).
4. An internet connection is needed to load Google Fonts. The site still works without it, using fallback fonts.

## Notes

- The forms (search, filters, contact, booking) are front-end only and are not connected to a server.
- The details page shows the Single Room as a sample listing.
- Names, phone numbers and email addresses are sample data for this assignment.
- A modern, up-to-date browser is recommended because the page switching uses the CSS `:has()` selector.

## Author

Ibrahim Orda Bangura