# Photo to 4:6 portrait, under 2 MB

Single-file web page (index.html). Upload any photo; it is rotated upright from EXIF orientation, centre-cropped to a 4:6 portrait, compressed below 2 MB as JPEG, and downloaded. Runs fully in the browser.

How it handles a 10 MB sideways HEIC:
- Decode: `createImageBitmap(file, {imageOrientation: 'from-image'})` applies the EXIF orientation so a sideways phone photo comes out upright. Safari decodes HEIC natively; on Chrome/Firefox it falls back to heic2any (loaded only when needed) to convert HEIC to JPEG first.
- Crop: the largest centred 4:6 rectangle is computed from the upright dimensions.
- Size: the long edge is capped at 3000 px, then JPEG quality steps down from 0.92 to 0.5; if still over 2 MB the resolution shrinks by 20% and it retries, so a 10 MB input reliably lands under 2 MB.
- Privacy: nothing leaves the browser; object URLs are revoked when replaced.
