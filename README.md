# WFO Compliance Tool — v1.0

A lightweight, client-side (no backend) web tool to calculate Work-From-Office (WFO) compliance based on location, month, and leave days. Built as a single static HTML page with two images (logo + background).

## 1. What’s in this package
- `index.html` — the entire application (HTML/CSS/JS).
- `Tlogo.jpg` — header logo (left-aligned in the fixed header).
- `TsystemsOffice.jpg` — main-area background image.
- `README.md` — this deployment & operations guide.
- `RELEASE-NOTES.md` — version, changes, known limitations.

## 2. Tech Overview
- Pure static site: **HTML + CSS + Vanilla JS**.
- No server-side code, no database, **runs entirely in the browser**.
- Works on modern Chromium (Chrome/Edge), Firefox, and Safari.

## 3. Directory Structure
The files can be hosted in any static web root. Keep images next to `index.html`:

## 4. Configuration knobs (inside HTML)
- **Working days per location/month**: See `workingDaysByLocation` in the `<script>` section of `index.html`.  
  Update values as needed (e.g., for Bangalore).
- **UI text/notes**: Update the “Additional Notes” list in HTML.
- **Version text**: Footer right shows `v1.0` (editable in footer HTML).

## 5. How to Deploy

### Option A — Nginx (Linux)
1. Copy files to a directory, e.g., `/var/www/wfo/`.
2. Add a server block (example):
server {
listen 80;
server_name wfo.example.com;
root /var/www/wfo;
 index index.html;

 location / {
   try_files $uri $uri/ =404;
 }
}
3. `sudo nginx -t && sudo systemctl reload nginx`
4. Access: `http://wfo.example.com/`

### Option B — Apache HTTPD
1. Copy files to your DocRoot, e.g., `/var/www/html/wfo/`.
2. Optional `.htaccess`:
Options -Indexes DirectoryIndex index.html
3. Access: `http://server/wfo/`

### Option C — IIS (Windows)
1. Create a folder in your IIS site (e.g., `C:\inetpub\wwwroot\wfo`).
2. Copy `index.html`, `Tlogo.jpg`, `TsystemsOffice.jpg`.
3. In IIS Manager:
- Add Virtual Directory (Alias: `wfo`, Physical path: the folder).
- Ensure Static Content feature is enabled.
4. Access: `http://server/wfo/`

### Option D — Amazon S3 (Static Website Hosting)
1. Create S3 bucket (e.g., `wfo-tool-company`), enable **Static website hosting**.
2. Upload files. Set **index document**: `index.html`.
3. Make objects public (or use CloudFront with OAC).
4. Use the S3 website endpoint or CloudFront URL.
### Option E — GitHub Pages (public/internal GH)
1. Create a repo with the files at the repo root.
2. Settings → Pages → Deploy from **main** branch, root.
3. Use the Pages URL provided.

### Option F — SharePoint (intranet)
- Upload files into a **SharePoint Site Assets** library or a dedicated library.
- Link directly to `index.html`.  
- Some tenants block HTML execution; in that case, use an internal static hosting alternative (IIS/Nginx) and share the link.

## 6. Caching & Updates
- Static content may be cached by browsers/CDNs.  
- When updating images or HTML, **bump version** (footer) and consider cache-busting 
query strings, e.g., `Tlogo.jpg?v=1.0.1`.
- Recommended naming: `wfo-compliance-tool_v1.0.zip`, `v1.0.1`, etc.


## 7. Security & Privacy
- No data is sent to a server; all calculations are client-side.
- Ensure the hosting domain uses HTTPS if available.
- If served internally, restrict access using standard network/identity controls.

## 8. Accessibility & Browser Support
- Semantic headings and keyboard-friendly form fields.
- Tested on latest Chrome/Edge.  
- If used on older IE versions, not supported.

## 9. Operations
- **Monitoring**: Availability can be covered by standard web uptime checks.
- **Backups**: Version the files in source control or artifact storage.
- **Rollbacks**: Keep previous zip; rollback is just file replacement.

## 10. Contacts & Ownership
- **Product Owner**: (Vijay.kesharwani@t-systems.com)
- **Tech/IT Contact**: (Telco/DigitalSolutions/Mace)
- **Hosting**: (Platform/Environment)
- **Support Window**: (e.g., 9:00–18:00 IST)
