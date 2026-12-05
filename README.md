ALBERTO WATCH COMPANY
Timeless Elegance. Designed for Time.

ALBERTO WATCH COMPANY is a responsive, single-page luxury watch company
website created as a front-end academic demonstration project. It
presents watch collections, product information, pricing, technology
details, a visual gallery, store information and a contact enquiry
section.
Table of Contents
- Project Overview
- Main Website Sections
- Features
- Technologies Used
- Project Structure
- How to Run the Project
- How to Customize
- Configuration Before Publishing
- Project Limitations
- Browser and Usage Notes
Project Overview
The website uses a luxury-inspired visual style to introduce the watch
company and its product range. It is built with HTML, CSS and
JavaScript, with Bootstrap and jQuery used for layout and interface
behavior.

The project is a front-end website. Product information is demonstration
content and is maintained in the website's JavaScript code.
Main Website Sections
1. Home -- Main hero area introducing the watch company.
2. Collections -- Watch catalogue with product cards and category
   filtering.
3. Price List -- A table displaying catalogue product names and
   prices.
4. Technology -- Information about watch technology and features.
5. Gallery -- Watch and brand imagery with an image popup.
6. Store Locator -- Store information and an optional browser
   location feature.
7. About -- Company introduction and brand information.
8. Contact -- Contact enquiry form.
The page also includes a trust-information band, service callout,
visitor counter and a live information ticker.
Features
- Responsive navigation and page layout for desktop, tablet and mobile
  screens.
- Luxury-style hero section and company presentation.
- Product cards populated from the JavaScript product catalogue.
- Category filter buttons for browsing products.
- Product search across product names and related catalogue details.
- Product details popup/modal showing product information, image and
  price.
- Price list generated from the catalogue data.
- Technology information section.
- Gallery images with an enlarged image popup.
- Store locator information.
- Optional browser geolocation, subject to visitor permission and
  browser support.
- Contact enquiry form that opens the visitor's default email
  application using a mailto: link.
- Browser-based visitor counter using localStorage and
  sessionStorage.
- Live date, time and location ticker.
Technologies Used
  Technology / Library   Purpose
  HTML5                  Website structure and content
CSS3                   Styling, layout and responsive presentation
Bootstrap 5.3.3        Responsive layout and interface components
JavaScript             Product data and interactive features
jQuery 3.7.1           DOM interaction and event handling
Font Awesome 6.5.2     Interface icons
Google Fonts           Cinzel, Cormorant Garamond and Montserrat typography

Bootstrap, jQuery, Font Awesome and Google Fonts are loaded from
external CDNs/services. An internet connection is therefore required for
these external resources to load.
Project Structure
ALBERTO_WATCH_COMPANY/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── images/
    ├── logo.png
    ├── hero.jpg
    ├── about-watch.jpg
    ├── store-hero.jpg
    ├── store-display.webp
    ├── product1.jpg
    ├── product2.jpg
    ├── ...
    ├── product16.jpg
    ├── gallery1.jpg
    ├── gallery2.jpg
    ├── gallery3.jpg
    ├── gallery4.jpg
    ├── gallery1-large.jpg
    └── gallery4-large.jpg
Main files:
- index.html -- Contains the website layout, page sections, product
  and gallery markup, forms and modal structures.
- style.css -- Contains the website design, typography, colors,
  layout and responsive styling.
- script.js -- Contains product catalogue data and the
  JavaScript/jQuery behavior for filtering, search, popups, contact
  enquiries, visitor counter, geolocation and ticker.
- images/ -- Contains the logo, hero, product, gallery and store
  images used by the website.
How to Run the Project
Option 1: Open in a browser
1. Download and extract the project ZIP file.
2. Open the ALBERTO_WATCH_COMPANY project folder.
3. Locate index.html.
4. Double-click index.html to open it in a modern web browser.
Option 2: Run with Visual Studio Code (Recommended)
1. Install and open Visual Studio Code.
2. Select File → Open Folder.
3. Choose the ALBERTO_WATCH_COMPANY folder.
4. If not already installed, install the Live Server extension.
5. Right-click index.html.
6. Select Open with Live Server.
No Node.js installation, package installation or build command is
required for this project.
How to Customize
Change website content
Edit the relevant section in index.html.
Change design and layout
Edit style.css to update colors, fonts, spacing, backgrounds,
animations and responsive breakpoints.
Update products
Open script.js and edit the product catalogue data. Keep the product
image paths consistent with the files inside the images folder.
Replace images
1. Add the new image to the images/ folder.
2. Update the corresponding image path in index.html or script.js.
3. Keep file names and extensions accurate.
4. Test the page after replacing images.
Configuration Before Publishing
The following items should be checked before using the website publicly:
1. Logo image path: The supplied index.html currently contains a
   computer-specific Windows path for the logo. Replace it with a
   relative project path such as:
   <img src="images/logo.png" alt="Alberto Watch Company logo">
2. Contact email: In script.js, update the CONTACT_EMAIL
   constant. The current value is a demonstration/example address
   (info@albertowatch.example).
3. Store address: In script.js, review the STORE_ADDRESS
   constant and verify the address displayed in the Store Locator
   section. The supplied source currently contains a Lagos, Nigeria
   address; replace it with the correct business details if required.
4. Product catalogue: Product names, descriptions, categories and
   PKR prices are demonstration content. Verify all product details,
   prices and availability before any commercial use.
5. External resources: Confirm that the required CDN and Google
   Fonts resources are available, or download and configure local
   copies if the site must work offline.
Project Limitations
- This project is a front-end demonstration website.
- It does not include a PHP or other server-side backend.
- It does not include a database or persistent server-side product
  management.
- It does not include user registration, login or admin dashboard
  functionality.
- It does not include online payment processing, checkout or order
  management.
- It does not include server-side inventory or stock management.
- The contact form does not send messages directly to a server. It
  opens the visitor's configured email application.
- The visitor counter uses the current browser's local storage and is
  not a real website-wide visitor analytics system.
These features should not be considered implemented unless a separate
backend and related services are developed and connected.
Browser and Usage Notes
- Use a modern browser such as Google Chrome, Microsoft Edge or
  Firefox.
- An internet connection is needed for externally hosted Bootstrap,
  jQuery, Font Awesome and Google Fonts resources.
- Browser geolocation requires the visitor's permission and generally
  works on HTTPS or localhost.
- The contact enquiry feature depends on a configured email
  application and a valid contact email address.
- Test the website at desktop, tablet and mobile screen sizes after
  making changes.
Project Type
Front-end website / academic demonstration project
ALBERTO WATCH COMPANY
Timeless Elegance. Designed for Time.