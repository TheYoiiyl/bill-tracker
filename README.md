# Bill Tracker

A simple phone app for credit card due dates and recurring bills. It installs to your home screen and works offline. Your data stays on your phone.

- **Upcoming**: what's overdue, due this week, and due later, with totals for the month
- **Calendar**: a month view of every payment
- **Cards**: balances, limits and utilization for each credit card, with an estimate of the next minimum payment and the balance left after it
- **Past card payments**: each one shows how it compared with the minimum ("$80.00 extra"), and can be corrected
- **Charts**: bills month by month and by category, for the last 6 or 12 months or the next 6; tap a month or category for details
- **Left over**: type in your monthly income to see what's left after bills each month, and which month is the tightest
- **Pay**: mark a bill paid and it moves to the next due date (weekly, every 2 weeks, monthly, quarterly, every 6 months, yearly, or one-time)
- **Autopay**: bills marked autopay are recorded as paid automatically (for cards, the minimum)
- **Reminders**: alerts through your phone's calendar, on the due date or 1 to 7 days before
- **Backup / restore**: a JSON file, for moving to a new phone

## How the card estimates work
- **Minimum payment**: 1% of the balance plus the month's interest, rounded up to a whole dollar, or a flat $35 if that's higher. Each card can have its own percentage and flat amount.
- **Your statement wins**: type in the real minimum and the app uses it for that bill. A small one also shows the app your bank's flat amount.
- **Balance left**: after a payment, what's left picks up a month of interest before the next bill. New purchases aren't counted until you update the balance.

These are estimates. Always pay at least what your statement says.

## Install
Scan the QR code (`qr-code.png`) or open the site link on your phone, then:
- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ → Install app

It's plain HTML, CSS and JS with no build step. Host the folder on any static HTTPS host, such as GitHub Pages.
