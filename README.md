# PDF Sign

A simple PDF signing app that runs in your browser.

**Live app:** https://sommon4.github.io/pdf-sign/

## What it does

1. Open a PDF (button or drag and drop).
2. Make a signature: draw it, type it, or use an image of it.
3. Tap the page to put the signature there. Drag it to move it. Use the blue handle to resize it.
4. Add text or today's date if necessary.
5. Download the signed PDF (`<name>-signed.pdf`).

## Privacy

The PDF stays on your device. The app has no server and sends no data.
If you select "Keep this signature on this device", the signature is kept in your browser's local storage only.

## Limits

- This app adds a picture of your signature to the page (a visual e-signature). It does not add a cryptographic digital signature (certificate-based, PAdES).
- Text and dates are added as pictures, so you cannot select or search them in the signed file.
- Password-protected PDFs must be unlocked first.

## Technical notes

- One file: `index.html`. No build step.
- Libraries are in `lib/`, so the app works offline and from `file://`:
  - [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0) shows the pages.
  - [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (MIT) writes the signed file.
- Rotated pages (`/Rotate` 90, 180, 270) are supported.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## License

MIT
