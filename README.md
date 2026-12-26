# Nico Trilles — Personal Website

A personal portfolio website built with plain HTML, CSS, and JavaScript. It presents my background, projects, resume, and contact information through a simple, responsive interface.

## Tech Stack

- **HTML5** — Page structure and content
- **CSS3** — Layout, styling, and responsive design
- **JavaScript** — Mobile navigation and interactive behavior
- **Web3Forms** — Contact form submission and email delivery

## Project Structure

```text
nicotrilles.github.io/
├── index.html
├── assets/
├── filestructure.txt
├── README.md
└── portfolio/
    ├── index.html
    ├── about.html
    ├── projects.html
    ├── resume.html
    ├── contact.html
    ├── css/
    │   ├── style.css
    │   └── contact-form.css
    ├── js/
    │   └── main.js
    └── README.md
```

## Features

- Responsive portfolio layout
- Home, About, Projects, Resume, and Contact pages
- Mobile navigation
- Contact form with name, email, subject, and message fields
- Contact form submissions handled by Web3Forms
- GitHub and LinkedIn links

## Contact Form

The contact page uses Web3Forms to receive messages without requiring a custom backend.

The form collects:
- Visitor's name
- Visitor's email address
- Message subject
- Message content

The Web3Forms access key is configured in the contact form's HTML. It is intended for public client-side use and should not be treated as a private credential.

## Hosting and Deployment

**Current status: Not yet deployed to Cloudflare Pages.**

Cloudflare Pages is the intended hosting platform. Deployment configuration and live-site testing are still pending.

## Development Notes

- The project uses plain HTML, CSS, and JavaScript.
- No frontend framework or custom backend is currently required.
- The contact form should be tested after deployment to confirm successful message delivery.
- Keep the repository structure intact when updating or adding pages and stylesheets.