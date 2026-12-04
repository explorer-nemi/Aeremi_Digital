# AEREMI DIGITAL

**Every Occasion Deserves Its Own Website.**

AEREMI DIGITAL creates personalized, shareable mini websites for weddings, birthdays, engagements, anniversaries, baby showers, naming ceremonies, housewarmings, graduations, and other special occasions.

This repository contains the AEREMI DIGITAL business website, its invitation-template collection, and a sample wedding invitation demo.

---

## Overview

The website is a lightweight, responsive front-end project. Visitors can explore the brand, browse invitation designs, view the available sample demo, and contact AEREMI DIGITAL through WhatsApp.

### Main features

- Responsive landing page for the AEREMI DIGITAL brand
- Invitation template collection
- Template data managed from a central JavaScript array
- Category filters generated from template categories
- Template search and sorting
- WhatsApp enquiry buttons with pre-filled messages
- Shared navigation and footer
- Light and dark theme support, with the selected theme saved in the browser when storage is available
- Sample Royal Wedding invitation page
- Feedback form link
- SEO page titles, descriptions, and social-sharing metadata

## Technology stack

| Technology / tool | Purpose |
|---|---|
| **HTML5** | Page structure and content |
| **CSS3** | Layout, styling, responsive design, and themes |
| **JavaScript (Vanilla JS)** | Template data, search, filters, navigation, theme switching, and WhatsApp interactions |
| **Google Fonts** | Typography (Cormorant Garamond, Inter, and Manrope on the main website) |
| **Google Forms** | External feedback form |
| **WhatsApp Click-to-Chat** | Customer enquiries |
| **Visual Studio Code** *(recommended)* | Code editor |
| **Live Server extension** *(optional)* | Local preview during development |
| **Git / GitHub** *(optional)* | Version control and source-code hosting |

**No Python, Node.js, npm, React, or build process is required by the current project.** The website uses standard HTML, CSS, and browser-native JavaScript.

## Project structure

```text
Aeremi_Digital/
├── index.html
├── templates.html
├── README.md
│
├── assets/
│   └── logo/
│       ├── icon.png
│       └── logo.png
│
├── css/
│   └── style.css
│
├── js/
│   ├── config.js
│   ├── main.js
│   ├── templates.js
│   └── whatsapp.js
│
└── demos/
    └── royal-wedding.html
```

### Important files

| File | Description |
|---|---|
| `index.html` | Main AEREMI DIGITAL homepage |
| `templates.html` | Invitation template collection page |
| `css/style.css` | Main website styles and responsive layouts |
| `js/config.js` | Central settings for WhatsApp, feedback, pricing, and contact details |
| `js/main.js` | Shared navigation, footer, theme handling, and common page interactions |
| `js/templates.js` | Template data and template collection behaviour |
| `js/whatsapp.js` | WhatsApp URL generation and click handling |
| `demos/royal-wedding.html` | Sample Royal Wedding invitation mini website |
| `assets/logo/` | Brand logo and favicon |

## Getting started

### Requirements

- A modern web browser (Chrome, Edge, Firefox, or Safari)
- A code editor such as Visual Studio Code *(recommended)*

There is no dependency installation step.

### Run the website locally

**Option 1 — Open directly**

1. Download or clone the repository.
2. Extract the project folder if it is a ZIP file.
3. Open `index.html` in your browser.

**Option 2 — Use VS Code Live Server (recommended for development)**

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

The browser will open the local website. Save your files to see changes after the page refreshes.

You can also open `templates.html` directly to view the template collection.

## Configuration

Update the business settings in:

```text
js/config.js
```

Current configuration:

```javascript
const WHATSAPP_NUMBER = "919099622301";
const FEEDBACK_FORM_URL = "https://forms.gle/f1GZe3WFmUGRxBTu9";
const PRICE_PLACEHOLDER = "Price on request";
const CONTACT = {
  email: "hello@your-domain.com",
  instagram: "https://instagram.com/your-handle"
};
```

Before publishing, review these values:

| Setting | What to update |
|---|---|
| `WHATSAPP_NUMBER` | Business WhatsApp number in international format, digits only. For India, begin with `91`. |
| `FEEDBACK_FORM_URL` | Public URL of the feedback form |
| `PRICE_PLACEHOLDER` | Pricing text displayed by the website |
| `CONTACT.email` | Official business email address |
| `CONTACT.instagram` | Official Instagram profile URL |

The email and Instagram values currently contain placeholders and should be replaced before launch.

**Security note:** `config.js` is downloaded by visitors' browsers. Never store passwords, private API keys, access tokens, or confidential information in this file.

## Managing invitation templates

Template information is maintained in:

```text
js/templates.js
```

The `TEMPLATES` array contains the template records used by the collection. Add a new object to this array to add a design.

Example:

```javascript
{
  id: "WD004",
  name: "Garden Wedding",
  cat: "Wedding",
  desc: "A fresh floral design for an elegant celebration.",
  a: "#315b45",
  b: "#e4eadc",
  demo: null,
  order: 25
}
```

### Template properties

| Property | Description |
|---|---|
| `id` | Unique template ID, such as `WD004` |
| `name` | Template name shown to visitors |
| `cat` | Occasion category |
| `desc` | Short template description |
| `a` | Primary template colour |
| `b` | Secondary template colour |
| `demo` | Relative path to a demo page, or `null` if no demo is available |
| `order` | Numeric value used for ordering |

### Adding a template

1. Open `js/templates.js`.
2. Find the `TEMPLATES` array.
3. Add a new object with a unique ID.
4. Set its name, category, description, colours, demo path, and order.
5. Save the file and refresh the template page.

A category used in the template data can be used to generate a category filter. If a template has `demo: null`, it is shown as having a demo coming soon. When its demo page is ready, set `demo` to the correct relative path, for example:

```javascript
demo: "demos/garden-wedding.html"
```

Keep IDs unique and check that every demo path points to a real file.

## Creating a new invitation demo

Use `demos/royal-wedding.html` as the existing example when creating another invitation mini website.

1. Create a new HTML file inside the `demos/` folder.
2. Build and test the invitation layout on mobile and desktop.
3. Add the required links and invitation details.
4. If the page uses the shared WhatsApp helper, include the shared scripts using paths relative to the `demos/` folder:

```html
<script src="../js/config.js"></script>
<script src="../js/whatsapp.js"></script>
```

5. Add the demo's relative path to the corresponding template object in `js/templates.js`.
6. Test the demo link from `templates.html`.

The current Royal Wedding page is a sample/demo. Its event details and RSVP interaction should not be treated as a production guest-response system. Connect a form service or backend if real RSVP submissions need to be collected and stored.

## Customization guide

| To change... | Edit this file |
|---|---|
| Homepage text and sections | `index.html` |
| Template collection page content and layout | `templates.html` |
| Colours, typography, spacing, responsive styles | `css/style.css` |
| WhatsApp number, feedback URL, price text, contact details | `js/config.js` |
| Template names, categories, descriptions, colours, demo paths | `js/templates.js` |
| Shared header, footer, navigation, theme behaviour | `js/main.js` |
| WhatsApp click behaviour | `js/whatsapp.js` |
| Brand logo and favicon | `assets/logo/` |

When replacing logo files, keep the existing filenames or update the corresponding image paths in the HTML/JavaScript.

## Deployment

AEREMI DIGITAL is a static website and can be deployed to any hosting service that serves HTML, CSS, JavaScript, and image files.

Possible hosting platforms include:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Traditional web hosting with static-file support

### General deployment steps

1. Upload the project to your hosting provider or connect its GitHub repository.
2. Set the publish/root directory to the folder containing `index.html`.
3. Do not configure a build command or package installation command for the current project.
4. Deploy the website.
5. Open the live URL and test the homepage, template collection, demo page, theme switch, and enquiry links.
6. Configure a custom domain through your hosting provider if required.

## Pre-launch checklist

- [ ] Replace the placeholder email address.
- [ ] Replace the placeholder Instagram URL.
- [ ] Verify the WhatsApp number and test enquiry buttons.
- [ ] Verify the feedback form URL.
- [ ] Confirm the pricing text.
- [ ] Check all template names, categories, descriptions, and colours.
- [ ] Verify every template demo link.
- [ ] Test the website on mobile, tablet, and desktop.
- [ ] Check that the logo, favicon, fonts, and other assets load correctly.
- [ ] Review page titles, meta descriptions, and social-sharing previews.
- [ ] Confirm that any real RSVP workflow is connected to a service that receives and stores submissions.

## Current project scope and limitations

- This repository is a **front-end static website**.
- It does not currently include a server-side application, database, user authentication, customer dashboard, payment gateway, or order-management system.
- Customer enquiries are opened in WhatsApp; they are not stored in a website database.
- The feedback link opens an external Google Form.
- The included Royal Wedding page is a sample invitation, not a complete hosted invitation-management or RSVP backend.
- Google Fonts and externally hosted resources require an internet connection.
- The contact email and Instagram URL in the current configuration are placeholders and need updating.

## License and third-party assets

No license file is included in the project. Unless a license is added, treat the project source code and AEREMI DIGITAL brand assets as proprietary. Check the applicable usage terms and permissions for third-party fonts, images, and other external assets before using them commercially.

---

**AEREMI DIGITAL**  
*Every Occasion Deserves Its Own Website.*
