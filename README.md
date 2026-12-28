# Awesome Electronics Store

Responsive starter business management system for a retail electronics shop.

## Run locally
1. Install Node.js (LTS).
2. Clone this repository.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL shown by Vite.

## Deploy free with Netlify
1. Sign in to Netlify.
2. Choose **Add new site → Import an existing project**.
3. Connect GitHub and select `Di-Ost/awesome-electronics-store`.
4. Build command: `npm run build`.
5. Publish directory: `dist`.
6. Deploy. Netlify will provide a free `.netlify.app` address.

## Current scope and important notes
This first version includes a responsive dashboard, product catalogue, stock tracking, sales recording, CSV export, sales summaries and payment-method recording for Cash, MTN Mobile Money and Airtel Money. Data is currently stored in the browser on the device used. It is a prototype and is not yet a secure multi-user production system.

Before real business use, connect a hosted database and authentication, enforce Owner/Manager/Employee permissions on the server, add customer and expense workflows, audit logs, backups and reporting. MTN MoMo and Airtel Money require approved merchant accounts, API credentials and payment callback verification; selecting a payment method here does not move money.
