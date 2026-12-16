# Elsewhere — Travel Photo Organizer

A static, local-first photo archive. It groups imported photographs by place name and sorts places alphabetically (A–Z by default).

## Run it
Open `index.html` in a modern browser, or publish the `travel-photo-organizer` folder with GitHub Pages.

## Privacy
- Photos are read from the device using the browser file picker.
- Photo files and their metadata are stored in the browser's IndexedDB on that device.
- There is no photo upload, account, analytics, or backend.
- Export archive downloads a JSON metadata backup. It does not include the photo files; keep the originals backed up separately.
- Clearing browser/site data can delete this local archive. Export the metadata and retain original photos.

## Location details
JPEG EXIF GPS coordinates are detected locally. For privacy and reliability, this version does not send coordinates to a geocoding service; it cannot automatically translate coordinates into city names. Select **Edit place** on a photo to assign its city/town and country. Photos without a place appear under **Unsorted photos** until you label them.

Most iPhone photos can be selected through the system photo picker. HEIC previews depend on browser support; GPS extraction in this version supports JPEG EXIF. If a photo has had its location metadata stripped, add its place manually.

## Files
- `index.html` — page structure
- `styles.css` — responsive styling
- `app.js` — IndexedDB storage, JPEG GPS metadata parsing, grouping, sorting and export

No build step or external JavaScript dependency is required.