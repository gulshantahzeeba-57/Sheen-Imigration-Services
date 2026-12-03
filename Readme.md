# Sheen Immigration Services — Landing Page

A responsive, single-page marketing website for **Sheen Immigration Services**, a consultancy focused on Australian migration (skilled work, student and family visas). The page is built with plain HTML, Bootstrap 5 and a little jQuery, so it needs no build step.

## Features

- Responsive header with contact bar, "Check Eligibility" button, collapsible navigation and search box
- Full-screen hero carousel with two slides and call-to-action buttons
- **Visa Categories** cards: Skilled Work Visas, Student Visas, Family Visas
- **About Us** block with professional immigration guidance details
- **Eligibility Assessments** section with checklist and call-to-action
- Client **testimonials** slider (Owl Carousel, 1 card on mobile, 3 on desktop)
- **Visa Guidance** section with an FAQ accordion (5 questions)
- **Blog** section with the latest Australian immigration insights
- Footer with quick links, explore links, contact details, social icons and newsletter field

## Tech Stack

| Purpose | Library |
| --- | --- |
| Layout and components | Bootstrap 5 (`css/bootstrap.min.css`, `js/bootstrap.bundle.min.js`) |
| Icons | Font Awesome (`css/all.min.css`) |
| Testimonial slider | Owl Carousel (`css/owl.carousel.min.css`, `css/owl.theme.default.min.css`, `js/owl.carousel.min.js`) |
| DOM and plugin support | jQuery 3.7.1 (`js/jquery-3.7.1.min.js`) |
| Custom styling | `css/style.css` |

## Project Structure

The page expects this folder layout next to `index.html`:

```
project/
├── index.html
├── css/
│   ├── bootstrap.min.css
│   ├── all.min.css
│   ├── owl.carousel.min.css
│   ├── owl.theme.default.min.css
│   └── style.css
├── js/
│   ├── jquery-3.7.1.min.js
│   ├── bootstrap.bundle.min.js
│   └── owl.carousel.min.js
├── webfonts/            # required by Font Awesome (all.min.css)
└── images/
    ├── logo.png, footer-logo.png
    ├── Hero Image 1.png, Hero Image 2.png
    ├── imigration1.png, imigration2.png, imigration3.png
    ├── girlteam.png, visaguid.png, section.png, badge.png
    ├── Abdullah.png, Ahmed.png, Sara.png, zainab.png
    └── *.svg (icons and social media logos)
```

> Only `index.html` was provided, so make sure the `css/`, `js/`, `webfonts/` and `images/` folders are present, otherwise the page will load without styles, scripts or pictures.

## Getting Started

1. Place `index.html` together with the folders above in one directory.
2. Open `index.html` in any modern browser, or serve the folder locally:

   ```bash
   # Python
   python -m http.server 8000

   # or Node
   npx serve .
   ```

3. Visit `http://localhost:8000`.

## Page Sections and Anchors

| Navigation link | Anchor | Notes |
| --- | --- | --- |
| Home | `#` | Top of the page |
| About Us | `#about-us` | |
| Visa Categories | `#visa-categories` | |
| Eligibility Assessment | `#eligibility-assessments` | |
| Blog | `#blog` | |
| Contact | `#` | Not linked to a section yet |

The FAQ accordion uses the id `faqAccordion` (items `faq1` to `faq5`) and the hero carousel uses `carouselExampleCaptions`.

## Customization

- **Contact details:** update the phone number and email in the header and footer (search for `+92 000 000 111 222` and `info@sheenimmigration.com`).
- **Hero slides:** edit the text and buttons inside `#carouselExampleCaptions`, and replace `images/Hero Image 1.png` / `Hero Image 2.png`.
- **Testimonials:** edit the cards inside `.testimonial-carousel`. Slider options (items per screen, speed, loop) are in the inline script at the bottom of `index.html`.
- **Colours and spacing:** custom helper classes such as `bg-teal`, `bg-blue`, `text-teal`, `fs_18` and `h_50` are defined in `css/style.css`.
- **Copyright:** the footer text is `Copyright © 2026 Sheen Inc.`

## Known Issues and To-Do

- The page `<title>` reads "Sheen **Imigration** Services" (missing an "m"), while the logo alt text says "Immigration".
- The phone number is still a placeholder (`+92 000 000 111 222`).
- The **Contact** menu link and some buttons point to `#` and are not connected to a real page or form.
- The search box and newsletter email field are not connected to any backend, so they do nothing on submit.
- Several image files have spaces in their names (for example `Hero Image 1.png`). This works, but renaming them to hyphenated lowercase names is safer for some servers.
- Several `alt` attributes are empty or set to `...`. Add descriptive text for accessibility and SEO.
- Some image names (`imigration1.png`, etc.) contain the same spelling mistake as the title.

## License

All rights reserved © 2026 Sheen Inc. Add a licence here if you plan to share the code.