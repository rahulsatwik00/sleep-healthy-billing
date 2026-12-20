# Sleep Healthy Billing – Version 2

This is a mobile-first, installable PWA. It stores data locally in the browser and works offline after its first load when served from a local web server or hosted over HTTPS.

## Run

Open `index.html` for a quick preview. For full PWA install/offline behavior, serve the `outputs` folder from any local or HTTPS web server, then open the address in Chrome or Edge.

Default first-use PINs:

- Admin: `1234`
- Invoice operator: `2468`

Change these immediately from **Business settings** while signed in as Admin.

## Included

- GST and non-GST invoices with CGST/SGST-style single-rate GST calculation and HSN/SAC capture.
- Customers, selling-product catalogue, invoice list, payment received/balance tracking.
- Printable invoice (use the print dialog's “Save as PDF”) and WhatsApp invoice summary sharing.
- Monthly CSV export compatible with Excel.
- JSON backup/restore.
- Separate Admin and Invoice operator PINs. Operator access is limited to invoice creation and invoice viewing/printing.
- No material-cost fields and no profit calculations.

## Install

### Android

Open the app URL in Chrome, tap the three-dot menu, then **Add to Home screen** or **Install app**. Use the same browser profile for the data you want to access.

### Windows

Open the app URL in Chrome or Edge. Use the install icon in the address bar, or choose **Install Sleep Healthy Billing** from the browser menu.

## Important local-only limitations

Each browser profile and device has its own local data. Android and Windows do not synchronize automatically. Use **Download backup** on one device and **Restore backup** on the other. PINs are a basic in-app lock; they are not protection against someone who can access browser storage or developer tools. There is no cloud account, SMS OTP, or remote recovery.
