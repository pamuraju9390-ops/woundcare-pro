# WoundCare Pro V3.0 — AI image workspace prototype

## What's new
- AI image workspace with file selection and mobile camera capture.
- Local JPG, PNG and WebP type and file-size checks.
- Image dimensions and resolution notice.
- Image preview and local preparation state.
- Example report layout clearly labelled as demonstration only.
- V2 case records remain compatible via the existing `wcp-demo-cases` localStorage key.
- Service worker cache version updated to V3.

## Deploy
Replace the six files in the root of the existing GitHub repository with these files and commit to `main`. GitHub Pages should redeploy automatically.

## Critical limitations
- No trained AI model is connected. The example report is not generated from the selected image.
- The image is previewed locally and is not uploaded to a server or saved with a case.
- Local file checks do not assess focus, lighting, clinical suitability, tissue type, infection, depth or perfusion.
- Existing records remain in browser localStorage; they are not encrypted, synchronized or suitable for production medical records.
- Use synthetic or approved de-identified images only during development. Do not upload identifiable patient images.
- Before clinical deployment, build a secure backend, authentication, consent workflow, encryption, role-based access, audit logging, retention/deletion and backup controls; validate the AI against clinician-labelled data and complete appropriate regulatory review.
