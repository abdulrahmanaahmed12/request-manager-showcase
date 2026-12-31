# TalBook

A private tool for a one-person service business. Paste a client's message, in Arabic or English, and it reads the service and the requested time, prices it, drafts a reply you send yourself, and keeps track of who paid what.

- One tap pastes a copied message; what you typed is kept if the connection drops, and the name and any amount the client mentioned are picked up
- Requests with clear next steps, suggested meeting times and no double booking
- Quotes, invoices and receipts in Arabic or English, editable before sending, shared as PDF, WhatsApp or email
- Income, expenses, repeating payments with reminders, balances and a monthly report
- Reminders for unpaid invoices and for tomorrow's appointment, a statement per customer, what a service was quoted before, and a Sunday money summary
- A delivery date with reminders, a deposit request before work starts, and a new request from an earlier one
- A count of waiting items on the app icon, and today's appointments even with no connection
- English and Arabic, desktop and phone
- Two versions: an n8n workflow that runs on your own computer, and a single-owner web app (Cloudflare Workers, D1, Google sign-in) that runs privately for its owner; there is no public demo

All names and numbers in the screenshots are sample data.

![The n8n workflow](screenshots/n8n-workflow.png)
![The n8n version on your own computer](screenshots/n8n-today.png)
![Dashboard](screenshots/dashboard.png)
![A request read from an Arabic message](screenshots/request.png)
![Requests](screenshots/requests.png)
![Expenses](screenshots/expenses.png)
![Invoice](screenshots/invoice.png)
![Quote in Arabic](screenshots/quote.png)
![Picking any time, with a clash warning](screenshots/pick-time.png)
![Sign in](screenshots/sign-in.png)

<img src="screenshots/phone-arabic.png" width="390" alt="Arabic on a phone">

## Screens in both languages

`screenshots/site/` holds the same screens in Arabic (`-ar`) and English (`-en`); the workflow image is shared.
