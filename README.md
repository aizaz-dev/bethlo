# Church Website (Next.js)

A responsive website for a local church, built with Next.js and the App Router. Visitors can read about the church, see upcoming events, browse the photo gallery, and send a message or a prayer request from the site.

**Live demo:** [bethlo.vercel.app](https://bethlo.vercel.app)

## Features

- About section with introduction, beliefs and communication pages
- Event calendar and photo gallery
- Contact form and prayer request form, sent by email through API routes
- Light and dark theme switcher
- Smooth page and section animations
- Fully responsive layout for phones, tablets and desktops

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React |
| Styling and motion | Tailwind CSS, Framer Motion |
| Theming | next-themes |
| Email | Nodemailer (SMTP) or Resend |
| Icons | Lucide, React Icons |
| Hosting | Vercel |

## Project structure

```
src/app/
├── about/          # introduction, belief, communication
├── calendar/       # upcoming events
├── gallery/        # photo gallery
├── contact/        # contact and prayer request forms
└── api/
    ├── contact/    # sends contact form messages
    └── prayer/     # sends prayer requests
```

## Getting started

```bash
git clone https://github.com/aizaz-dev/bethlo.git
cd bethlo
npm install
npm run dev
```

Open http://localhost:3000.

### Environment variables

Create a `.env.local` file for the email forms:

```
NEXT_PUBLIC_SITE_URL=
SMTP_HOST=
SMTP_PORT=
SMTP_SECURE=
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
# or, to send with Resend instead
RESEND_API_KEY=
```

## Author

Built by [Azaz Khan](https://github.com/aizaz-dev) at [Athena Sols](https://athenasols.com).
