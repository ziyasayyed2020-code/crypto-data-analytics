# Crypto Analysis Dashboard — Vercel Hosting

This static project makes the original Excel workbook publicly downloadable.

## Deploy with GitHub

1. Extract this ZIP file.
2. Create a new GitHub repository and upload the contents of the extracted folder.
   - `vercel.json`
   - `README.md`
   - `public/index.html`
   - `public/Crypto_Dashboard1.xlsx`
3. Sign in at https://vercel.com/ and choose **Add New → Project**.
4. Import the GitHub repository.
5. Set **Framework Preset** to **Other**.
6. Leave the **Build Command** empty. The output directory is set to `public` in `vercel.json`.
7. Click **Deploy**.

After deployment:
- Landing page: `https://YOUR-PROJECT.vercel.app/`
- Direct Excel download: `https://YOUR-PROJECT.vercel.app/Crypto_Dashboard1.xlsx`

## Important

Vercel hosts the workbook as a downloadable file. It does not run Excel macros/VBA or reproduce the interactive workbook interface in a browser. Users need a compatible spreadsheet application to use workbook features.
