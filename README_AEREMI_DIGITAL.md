# AEREMI DIGITAL

**Every moment, beautifully shared.**

AEREMI DIGITAL creates personalized, mobile-friendly mini websites for weddings, birthdays, engagements, anniversaries, baby showers, and other special occasions. Each page is designed to give an event its own shareable online space.

This repository contains the AEREMI DIGITAL showcase website and its invitation-template collection.

## Website overview

The website includes:

- **Home page** – brand introduction, occasion categories, featured designs, process, packages, FAQs, and contact calls to action.
- **Template collection** – browse designs by occasion, search by name or description, and sort the collection.
- **Template enquiry links** – send a pre-filled enquiry to AEREMI DIGITAL through WhatsApp.
- **Live sample** – a Royal Wedding invitation demo showing an example layout and interactions.
- **Responsive layout** – styling for desktop and mobile screens.
- **Light/dark theme** – theme selection is saved in the visitor's browser when local storage is available.
- **Feedback link** – opens the configured feedback form.

## Built with

This is a lightweight static website built with:

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Unsplash-hosted sample photography

There is no framework, package manager, build step, or server-side application required for the current website.

## Project structure

```text
Aeremi_Digital-main/
├── index.html                 # Main landing page
├── templates.html             # Searchable and filterable template collection
├── css/
│   └── style.css              # Main website styles
├── js/
│   ├── config.js              # WhatsApp, feedback, pricing and contact settings
│   ├── main.js                # Shared header, footer, theme and page interactions
│   ├── templates.js           # Template data, filters, search and template cards
│   └── whatsapp.js            # WhatsApp link helper and click handling
├── demos/
│   └── royal-wedding.html     # Example invitation website
└── assets/
    └── logo/
        ├── logo.png           # Main brand logo
        └── icon.png           # Browser favicon
```

## Getting started

### Option 1: Open the website

1. Download or clone this repository.
2. Extract the ZIP file, if downloaded.
3. Open `index.html` in a modern web browser.

For the best local testing experience, use a local development server.

### Option 2: Run a local server

Make sure Python is installed, then open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

On some systems, use:

```bash
python3 -m http.server 8000
```

Open this address in your browser:

```text
http://localhost:8000
```

To view the sample invitation, open:

```text
http://localhost:8000/demos/royal-wedding.html
```

Press `Ctrl + C` in the terminal to stop the server.

## Configuration

Most business contact and display settings are centralized in:

```text
js/config.js
```

Update the values in that file before publishing the website.

```javascript
const WHATSAPP_NUMBER = "919099622301";
const FEEDBACK_FORM_URL = "https://forms.gle/f1GZe3WFmUGRxBTu9";
const PRICE_PLACEHOLDER = "Price on request";
const CONTACT = {
  email: "hello@your-domain.com",
  instagram: "https://instagram.com/your-handle"
};
```

### Settings to review before launch

| Setting | What to do |
|---|---|
| `WHATSAPP_NUMBER` | Set the business WhatsApp number in international format, using digits only. For India, include `91` before the number. |
| `FEEDBACK_FORM_URL` | Add the correct public feedback form URL. |
| `PRICE_PLACEHOLDER` | Replace the placeholder with the pricing text you want visitors to see. |
| `CONTACT.email` | Replace `hello@your-domain.com` with the official business email. |
| `CONTACT.instagram` | Replace the sample Instagram URL with the official account URL. |

**Important:** `js/config.js` is delivered to every visitor's browser. Do not put passwords, private API keys, access tokens, or other secrets in this file.

## Managing invitation templates

Template information is maintained in:

```text
js/templates.js
```

The website builds the template cards and occasion filters from the `TEMPLATES` array. To add a design, add another object to that array.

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

### Template fields

| Field | Purpose |
|---|---|
| `id` | Unique template reference, such as `WD004`. |
| `name` | Name displayed on the template card. |
| `cat` | Occasion category used by the filters. |
| `desc` | Short description of the design. |
| `a` | First colour used in the template artwork. |
| `b` | Second colour used in the template artwork. |
| `demo` | Relative path to a demo HTML page, or `null` if no demo is ready. |
| `order` | Numeric ordering value used by the collection sorting. |

Use a unique ID for every template. If `demo` is `null`, the card displays **Preview coming soon**. When a demo page is ready, set `demo` to its relative path, for example:

```javascript
demo: "demos/garden-wedding.html"
```

The category filters are generated from the categories in the template data. A new category will therefore appear automatically in the full template collection. The home page's featured filter buttons are configured separately in `js/templates.js`.

## Adding another website page

The shared navigation is configured in `js/main.js`:

```javascript
const PAGES = [
  ["Home", "index.html"],
  ["Templates", "templates.html"]
];
```

To add a new top-level page:

1. Create the new HTML file in the project root.
2. Add its navigation label and filename to `PAGES` in `js/main.js`.
3. Include the shared CSS and JavaScript files used by the other main pages.
4. Add the shared header and footer elements:

```html
<header id="site-header"></header>

<!-- Your page content -->

<footer id="site-footer"></footer>
```

5. Include the scripts before the closing `</body>` tag, in this order:

```html
<script src="js/config.js"></script>
<script src="js/whatsapp.js"></script>
<script src="js/templates.js"></script>
<script src="js/main.js"></script>
```

For a page inside a subfolder, set the correct `data-root` value on the body and adjust asset paths so they point to the project root.

## Creating a new invitation demo

1. Create a new HTML file inside `demos/`.
2. Build the invitation page and test it on mobile and desktop.
3. Add a link back to `../templates.html`.
4. If the page uses the shared WhatsApp helper, load `../js/config.js` and `../js/whatsapp.js` using the correct relative paths.
5. Add the demo path to the matching template object in `js/templates.js`.

The included `demos/royal-wedding.html` is a sample page. Its names, event information, and RSVP response are illustrative. **The sample RSVP form is demo-only: it does not submit or store guest responses.** A real RSVP workflow needs a connected form service or a backend.

## Customization

- **Global appearance:** edit `css/style.css`.
- **Homepage content and sections:** edit `index.html`.
- **Template collection page layout:** edit `templates.html`.
- **Template names, descriptions and colours:** edit `js/templates.js`.
- **WhatsApp, feedback and contact details:** edit `js/config.js`.
- **Shared navigation, footer and theme behaviour:** edit `js/main.js`.
- **WhatsApp message behaviour:** edit `js/whatsapp.js`.
- **Brand images:** replace the files in `assets/logo/`, keeping the same filenames or updating their references.

## Deployment

This project is static and can be hosted on any service that serves HTML, CSS, JavaScript and image files, including:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- A conventional web hosting account

General deployment steps:

1. Upload or connect the project folder to your hosting provider.
2. Set the project root to the folder containing `index.html`.
3. Deploy the files without a build command.
4. Open the deployed website and test the home page, template filters, demo links, theme switch, feedback link and WhatsApp buttons.
5. Test the website on both mobile and desktop.

If you use a custom domain, configure it through your hosting provider's domain settings.

## Before publishing checklist

- [ ] Confirm the WhatsApp number in `js/config.js`.
- [ ] Replace the placeholder email and Instagram URL.
- [ ] Confirm the feedback form URL.
- [ ] Set the intended pricing text.
- [ ] Check every template name, description, category and demo link.
- [ ] Clearly label templates that do not yet have a live demo.
- [ ] Test all WhatsApp enquiry buttons.
- [ ] Test the website on mobile, tablet and desktop.
- [ ] Check that all logo and image assets load correctly.
- [ ] Confirm that any real RSVP form is connected to a service that can receive and store responses.
- [ ] Review page titles, descriptions and social-sharing previews before launch.

## Notes and current limitations

- The current project is a front-end static website. It does not include a database, authentication system, customer dashboard, payment gateway, or server-side order management.
- Template enquiries are initiated through WhatsApp; they are not stored in this website.
- The feedback button opens the external form configured in `js/config.js`.
- The included Royal Wedding RSVP is a visual demonstration only and does not send responses anywhere.
- Google Fonts and sample Unsplash images are loaded from external services, so those assets require an internet connection.
- The package prices currently use the shared `PRICE_PLACEHOLDER` setting.

## License

No license file is included in this repository. Unless a license is added, the source code and brand assets should be treated as proprietary. Obtain the appropriate rights or permissions for any third-party images, fonts, or other assets used in the published website.

---

**AEREMI DIGITAL**  
*Every moment, beautifully shared.*

# AEREMI DIGITAL
Static site (HTML/CSS/vanilla JS). Open index.html, or serve: `python3 -m http.server`.
Edit js/config.js: WHATSAPP_NUMBER, FEEDBACK_FORM_URL, PRICE_PLACEHOLDER, CONTACT.
Add templates in js/templates.js. Add pages to PAGES in js/main.js once built.
