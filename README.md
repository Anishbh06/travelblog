# Travel Blog

A small travel blog built during my internship: a static frontend (HTML, CSS, JavaScript) served by an Express server, with MongoDB for data and a contact form that sends mail through Nodemailer.

Frontend demo (GitHub Pages): https://anishbh06.github.io/travelblog/ (the contact form needs the backend, which is not hosted).

## Run it

```bash
npm install
export MONGODB_URI="mongodb://localhost:27017/travelblog"   # any MongoDB
export SMTP_USER=...  SMTP_PASS=...                        # e.g. a Mailtrap sandbox inbox
npm start
```

The server listens on port 10000 (or `PORT`).

## Notes

- Credentials used to be hard-coded in `index.js`. They now come from environment variables, and `node_modules` is no longer committed.
- There are no automated tests yet.
