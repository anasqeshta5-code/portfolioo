# ANAS QESHTA — Personal Website

A responsive bilingual (English/Arabic) personal portfolio website for Anas Qeshta.

## Run locally
No build tools are required.

1. Extract the ZIP.
2. Open `index.html` in a browser, or run a local server:
   - Python: `python -m http.server 8000`
   - Then visit `http://localhost:8000`

## Deploy
Upload the entire folder to any static hosting provider (Netlify, Vercel static hosting, GitHub Pages, or your own web server).

## Included
- Responsive dark navy / electric blue / cyan visual identity.
- User-provided portrait and official ASD logo.
- English / Arabic language switch with LTR / RTL layout.
- Project category filters and a responsive project gallery with keyboard navigation.
- Scroll reveals and progress indicator.
- WhatsApp, email, personal Instagram, and ASD Instagram links.
- Search metadata, Open Graph / Twitter cards, Person structured data, a favicon, robots.txt, and sitemap.xml.
- A bilingual contact form that validates input and POSTs submissions to Formspree (`https://formspree.io/f/xqpbazqw`).

## Adding a project

Add a record to the `projects` array in `script.js` with its unique `id`, English and Arabic `title` and `description`, a `category` (`development`, `design`, or `branding`), and an `images` array of local paths. Add `cover` for a project-card image, and set `galleryLayout: 'masonry'` with matching `imageSizes` entries (`[width, height]`) to display a responsive masonry gallery. The project cards and galleries are generated from these records; gallery images are only loaded after a visitor opens a project.

## Before publishing
- Verify that the listed skills and tools reflect what you currently use.
- Add GitHub / LinkedIn links if you want them displayed.
- Confirm the Formspree form is active and its recipient email is verified in the Formspree dashboard.
- Test the contact form and check the recipient inbox and spam folder; Formspree may require email confirmation on its first submission.
- Add a real CV PDF before offering a download link; no CV file is currently included.
- Update canonical, Open Graph, sitemap, and structured-data URLs if the hosting address changes.

## Contact links configured
- WhatsApp: https://wa.me/972592585938
- Email: mailto:anasqeshta5@gmail.com
- Personal Instagram: https://www.instagram.com/anasqeshta07/
- ASD Instagram: https://www.instagram.com/asd_.it/
