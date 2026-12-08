# Northwind Studio – Hero + Client Intake/Booking Page

A responsive landing page with a hero section and a client intake and booking form, built entirely with free-tier tools (₹0).

**Live demo:** [https://northwindstudio.netlify.app/](https://northwindstudio.netlify.app/)

## Project context

This repository is my submission for the **Practical Screening Task** of the **AICTE-listed virtual internship "Web Development and No-Code Client Solutions Intern"** at **3SVK** (MSME Reg: UDYAM-TS-20-0182112).

- **Assignment:** Cohort 6 Screening & Workspace Assignment – Web Dev & No-Code
- **Cohort:** 21 Dec 2026 – 18 Jan 2027 (4 weeks | 160 hours | 4 credits | virtual | strictly ₹0 fee)
- **Task brief:** build a live, responsive Hero + Client Intake/Booking section using only ₹0 free-tier tools
- **Constraint followed:** no paid tools, subscriptions or licences

## Features

- Responsive hero section (mobile, tablet, desktop)
- "How it works" steps, client logo strip and testimonials
- Client intake form with validation: name, email, phone, service, budget, message
- Calendly-style booking calendar (past days and Sundays disabled) and time-slot picker
- Booking confirmation screen
- Theme switcher: Auto / Light / Dark modes and 5 accent colours, remembered between visits
- FAQ accordion, footer with contact details
- Scroll-in animations, turned off for users who prefer reduced motion
- SEO basics: meta description, Open Graph and Twitter tags

## Tech stack (all free)

| Purpose | Tool |
|---|---|
| Front end | HTML5, CSS3, vanilla JavaScript (no frameworks, no build step) |
| Hosting | GitHub Pages / Netlify (free tier) |
| Form submissions | Formspree free tier |
| Fonts | System font stack (no external requests) |

## Project structure

```
.
├── index.html   # entire site: <style> (design), HTML (content), <script> (behaviour)
└── README.md
```

## Run locally

Open `index.html` in any browser. No install needed.

## Free deployment

1. **GitHub Pages:** push this repo, then Settings → Pages → Deploy from branch → `main` / root.
2. **Netlify:** go to app.netlify.com/drop and drag in `index.html`.

## Connecting the form (receive real submissions)

**Formspree**
1. Create a free form at formspree.io and copy its endpoint URL.
2. In `index.html`, find `var FORM_ENDPOINT = "";` and paste the URL between the quotes.
3. Deploy, submit a test booking and confirm the email from Formspree.

## Customising (no coding needed)

- **Text:** open `index.html` in any text editor, use Find (Ctrl+F) to locate the words, change only the plain text and leave the `<tags>` alone.
- **Brand colours:** edit the values under `:root` in the `<style>` block.
- **Contact details, prices, client names, testimonials:** these are placeholders, so replace them with your real details.
- **Form destination:** the `FORM_ENDPOINT` line in the script.

## Notes

- Brand name, client names, testimonials, prices and contact details are sample content.
- Browser storage is used only to remember the visitor's theme choice.
