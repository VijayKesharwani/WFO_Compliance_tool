# WFO Compliance Tool — Release Notes

## Version: v1.0
**Release Date:** 2026‑02‑12

### New
- Initial release of the WFO Compliance Tool as a static web app.

### Features
- Location selection: Pune / Bangalore.
- Month selection with pre-configured working days.
- Leave input with validation:
  - Numbers only, up to 4 decimal places.
  - Blocks `e/E/+/-` and letters.
  - Cannot exceed total working days for the selected month & location.
- Calculation:
  - Threshold (Complied days / Total working days).
  - Actual working days.
  - Compulsory WFO days (ceil if decimal).
- Results table with improved column headings.
- Fixed header with company branding.
- Footer with version badge (`v1.0`).
- Additional Notes section, including public holiday information.

### Known Constraints
- Working days matrix is configured inline in `index.html`.  
  Changes require editing and redeploying the file.
- No server-side logging or analytics.
- Browser support: modern browsers only (Chrome/Edge latest).

### Next Candidates
- Externalize working days as a JSON (served from `/config/workingDays.json`).
- Optional export (PDF/CSV) of the calculation results.
- Add unit tests for calculator logic (if we move to a build pipeline).