# 🎓 Tiye Academy — course booking demo

[![HTML](https://img.shields.io/badge/HTML-single%20file-E34F26.svg?logo=html5&logoColor=white)](tiye/index.html)
[![Dependencies](https://img.shields.io/badge/dependencies-none-lightgrey.svg)](#how-to-run)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A one-page Arabic (RTL) course-booking site for a small training academy: the course
catalogue with dates and seats, a booking form that validates a name and an Egyptian phone
number, a confirmation screen, and a "my bookings" list that survives a page reload.

Built as a client prototype under NileCraft. **Ammar Abdelfattah.**

---

## How to run

There is nothing to install and nothing to build — the whole site is one file:

```bash
git clone https://github.com/marbdalftah72-spec/tiye-academy-demo.git
cd tiye-academy-demo
open tiye/index.html        # or just double-click it
```

It also works straight from the filesystem (`file://`), because it makes no network calls
beyond Google Fonts.

## What it does

| Section | Behaviour |
|---|---|
| Courses (`الدورات والمواعيد`) | Course cards with title, level, duration, start date, price and remaining seats |
| Booking (`تأكيد الحجز`) | Name + phone form; the phone must be a valid Egyptian mobile number, and the form refuses a course that is full |
| Confirmation (`تم تأكيد حجزك`) | Shows the booking reference and the course details |
| My bookings (`حجوزاتي`) | Lists the bookings stored in `localStorage`, so they survive a refresh |
| About / Contact | Academy blurb, small-group / market-trainer / attendance-certificate highlights, contact cards |

## How it is built

- **One HTML file** (`tiye/index.html`, ~43 KB) with inline CSS and vanilla JavaScript: no
  framework, no bundler, no build step.
- **Arabic-first RTL layout**, with the `lang="ar"` and `dir="rtl"` attributes set on the
  document so the whole page and its form controls flow correctly.
- **Booking state in `localStorage`** (`localStorage.getItem` / `setItem`) — deliberately
  client-side only, because this is a front-end prototype with no back end behind it.
- **Seat counts are static demo data.** There is no server, so a booking does not really
  reserve a seat and the numbers do not decrease for anyone else.

## What is deliberately not here

- No payment, no email confirmation, no admin screen: a real deployment needs a backend and
  a database, and this prototype is honest about being a front end.
- No automated tests: the interactive behaviour is small enough that it is verified by hand
  in the browser.

## License

MIT.
