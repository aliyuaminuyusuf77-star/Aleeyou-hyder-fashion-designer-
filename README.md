# ALEEYOU HYDER FASHION DESIGNER

A starter Node.js/Express + SQLite mobile-friendly web app (PWA).

## Run on a computer or hosting service
1. Install Node.js 18 or newer.
2. Copy `.env.example` to `.env`.
3. Set a long random `JWT_SECRET`, and choose a private admin email and password.
4. In this folder run:
   ```bash
   npm install
   npm start
   ```
5. Open `http://localhost:3000`.

## Run from an Android phone
You need a Node.js hosting environment or a cloud coding workspace that supports Node.js. Upload/extract this project, configure the environment variables, run `npm install` and `npm start`, then open the hosted HTTPS address in Chrome. Use Chrome's menu > Add to Home screen.

## Important
- The first admin account is created from `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env`. There is no public admin registration.
- Do not publish `.env`, database.sqlite, or admin credentials.
- This is a starter project, not a fully audited production payment system. Payment entries are records only; they do not verify bank transfers or process card payments.
- SQLite and uploaded files need persistent disk storage on your hosting provider. Some free hosting services erase local files when they restart or redeploy.
- For real customer use, add HTTPS, backups, rate limiting, stricter upload validation, privacy/terms pages, and professional security review.
