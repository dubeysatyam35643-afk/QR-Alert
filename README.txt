# Scan2Contact — zero-cost starter MVP

This is a starter project for Google Apps Script. It is not deployed yet.

## What it does
- Vehicle registration
- Unique vehicle ID and QR link
- Public contact request page
- Google Sheets storage
- Admin view of pending requests
- Click-to-open WhatsApp notification (manual send)

## Setup
1. Create a Google Sheet.
2. Copy its spreadsheet ID from the URL (between `/d/` and `/edit`).
3. Open https://script.google.com and create a new project.
4. Replace Code.gs with the contents of `Code.gs`.
5. Add an HTML file named `Index` and paste `Index.html`.
6. In Code.gs, set SPREADSHEET_ID and change ADMIN_PIN to a long private PIN.
7. Save. Select `setup` in the function dropdown and Run it; approve the requested permissions.
8. Deploy > New deployment > Web app. Execute as: Me. Access: Anyone (only if appropriate for your test account and Google Workspace policy).
9. Open the deployed `/exec` URL to register a test vehicle.
10. Scan the generated QR with a second phone. Submit a test request.
11. Open `/exec?admin=1`, enter your PIN, then use the WhatsApp button to manually send the alert.

## Important limitations
- WhatsApp sending is NOT automatic here. The button opens WhatsApp with a prefilled message; a person must press Send.
- The QR image is fetched from a third-party QR image service. For production, generate and host QR images using a trusted provider or a local QR library.
- This is a prototype, not production-ready. Before real public use, add rate limiting, stronger admin authentication, owner phone verification/OTP, privacy notice, deletion process, abuse reporting, and security review.
- Do not collect real customer data until you have reviewed privacy, security, and consent requirements.
- Apps Script quotas and availability apply. Google may change free-tier limits.
