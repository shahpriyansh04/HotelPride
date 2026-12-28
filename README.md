# Hotel Pride

The website of Hotel Pride in Bhandup West, Mumbai.

**[Demo](https://hotel-pride-2g5m.vercel.app)**

## What it does

- Pages for deluxe, executive and non-AC rooms, with photos and amenities
- A photo gallery and image carousels
- Location page
- A contact form that sends enquiries by email

## Built with

Next.js, Tailwind CSS, Radix UI, Swiper and Nodemailer.

## Run it locally

The contact form sends through Gmail. To use it, create `.env.local` with a Gmail address and an [app password](https://support.google.com/accounts/answer/185833):

```sh
GMAIL_USER=
GMAIL_PASS=
```

The recipient is set in [`src/lib/mail.js`](src/lib/mail.js).

```sh
npm install
npm run dev
```

Open http://localhost:3000.
