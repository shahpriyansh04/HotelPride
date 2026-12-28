# Hotel Pride

The website of Hotel Pride in Bhandup West, Mumbai.

**[Demo](https://hotel-pride-2g5m.vercel.app)**

![Home page](docs/screenshots/home.webp)

## The goal

Someone choosing a hotel wants to see the rooms, know where it is, and ask a question. The site does those three things and leaves out the rest.

## What was built

![Rooms page](docs/screenshots/rooms.webp)

- **Rooms.** Separate pages for non-AC, deluxe and executive rooms, with photos and amenities.
- **Gallery.** Photos of the hotel, with carousels that work by touch.
- **Location.** Where the hotel is.
- **Contact.** A form that sends the enquiry to the hotel by email, and confirms on screen that it was sent.

```mermaid
flowchart LR
  V[Visitor] --> F[Contact form] --> A[Next.js API route] --> G[Gmail] --> H[Hotel inbox]
```

## Tech stack and why

| Technology | What it does here | Why it fits |
|---|---|---|
| **Next.js** | Pages and the email route | Pages arrive as finished HTML, which helps search engines and slow phones. The form needs one small piece of server code, and it lives in the same project |
| **Tailwind CSS** | Layout and styling | Screen sizes are handled next to the markup, and most of the work here is layout |
| **Radix UI, shadcn/ui** | Menus, cards, form fields | Keyboard and screen-reader support is built in |
| **Swiper, React Responsive Carousel** | Photo carousels | Swiping on phones is hard to get right by hand |
| **Nodemailer** | Sends enquiries | Uses an ordinary Gmail account, so there is no email service to pay for |

## Decisions worth explaining

- **No database.** Rooms rarely change, so their details are in the code. Nothing needs backing up or updating.
- **Email instead of a booking system.** Enquiries arrive in an inbox. Live booking would need availability, payments and someone to keep them right.

## Limits

- Changing a room or photo needs a code change.
- The contact form has no spam protection.
- There is no online booking or availability.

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
