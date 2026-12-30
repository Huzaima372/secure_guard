# Secure Guard — React Frontend

A responsive multi-page security company website built with React + Vite.

## Included pages
- Home
- About Us
- Services
- Packages
- Industries
- Why Us
- Request a Quote
- Contact

## Features
- Responsive desktop/tablet/mobile UI
- React Router navigation
- Animated hover states and WhatsApp floating CTA
- PKR package pricing
- Working quotation form
- Quotation form opens WhatsApp with the entered details
- No backend required
- External image URLs from Unsplash for the visual content

## Check the quote flow on a phone

Use the [Secure Guard project walkthrough](https://aneeqorax.site/work/secure-guard/)
as a reference for the intended flow. To run the app locally, first confirm that
`src/main.jsx` and its imports are present. The current public snapshot is missing
that entry file, so use a complete checkout or a working preview for this test.

Enter fictional enquiry details and open the WhatsApp draft. Compare the draft
with the form, then go back and change one field. The second draft should reflect
the change.
Close both drafts without sending. Keep access codes and site security details
out of the enquiry.

## Run

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## WhatsApp
Change `WA_NUMBER` in `src/main.jsx` to your business WhatsApp number in international format without `+`.

This is frontend WhatsApp click-to-chat, not the official WhatsApp Cloud API. A real WhatsApp Cloud API requires a server-side integration because access tokens/secrets must not be exposed in browser code.
