# WoundCare Pro V2.0 prototype

## V2 features
- Live estimated area calculation (length × width)
- Repeat visits grouped by case reference
- Legacy V1 demo records are preserved and displayed
- Browser print dialog for saving a case-record report as PDF
- Service-worker cache version updated

## Deploy update
Replace the six files in the GitHub repository root with these versions and commit to `main`. GitHub Pages will redeploy automatically.

## Important limitations
- This is an educational/demo prototype, not a medical device or production clinical record system.
- Area is a rectangular approximation (length × width), not calibrated wound planimetry.
- Photograph selection is preview-only; images are not saved.
- Data remains in browser localStorage and is not encrypted or synchronized.
- Do not enter identifiable patient information or real patient photographs.
- AI inference is not implemented.
- Before clinical use, implement authentication, consent, encrypted storage, access controls, audit logs, backups, retention/deletion, clinical validation and applicable regulatory review.
