# Animated QR Transfer

An offline file-transfer page that sends a file as a looping sequence of QR codes and receives it with a camera.

## Use

Open `index.html` in a browser. For local/offline use, keep `qrcode.js` in the same folder. On the receiving device, use a browser with the built-in `BarcodeDetector` API and grant camera access.

Choose a file on the sender, then scan its animated frames from the receiver. Frames can arrive in any order; the receiver assembles and offers the completed file for download.

## GitHub Pages

The site is deployed automatically from the `main` branch using the workflow in `.github/workflows/pages.yml`.

## Third-party code

`qrcode.js` is the QR Code Generator for JavaScript by Kazuhiko Arase, distributed under the MIT license. Its license and attribution are included in the file.
