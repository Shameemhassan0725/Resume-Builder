# Resume Builder - Bug Fix Summary

## Errors Found & Fixed

### index.html

| # | Location | Error | Fix |
|---|----------|-------|-----|
| 1 | `<link>` tag | CSS path was `assets/css/main.css` but file was placed flat — **path mismatch** if the original flat structure was intended | Kept as `assets/css/main.css` to match consistent structure |
| 2 | Navbar logo `<img src>` | Hardcoded Windows absolute path `C:\Users\ADMIN\Desktop\resumebuilder\curriculum-vitae.png` — breaks on every other machine | Changed to relative path `assets/images/curriculum-vitae.png` |
| 3 | `<span class="navbar-brand-text">` | Tag was never closed (`</span>` missing) — malformed HTML | Added closing `</span>` after inner `<span>resume.</span>` |
| 4 | Header `<img src>` | Hardcoded Windows path `C:\Users\ADMIN\Desktop\resumebuilder\dublin-resume-templates.avif` | Changed to `assets/images/dublin-resume-templates.avif`; also added missing `alt` attribute |
| 5 | Section-one `<img src>` | Hardcoded Windows path for the SVG visual | Changed to `assets/images/visual.svg` |
| 6 | Section-two feature icons | Long hashed filenames (e.g. `feature-1-edf448...svg`) are asset-pipeline artifacts — not usable as static file names | Changed to clean relative paths: `assets/images/feature-1.svg`, `feature-2.svg`, `feature-3.svg` |
| 7 | Typo in `<h1>` | "make it **pas** the first round" | Fixed to "make it **past** the first round" |
| 8 | Typo in section-one paragraph | "**imporved** by data" | Fixed to "**improved** by data" |

---

### resume.html

| # | Location | Error | Fix |
|---|----------|-------|-----|
| 1 | `<link rel="stylesheet">` | Hardcoded Windows path `C:\Users\ADMIN\Desktop\resumebuilder\main.css` | Changed to relative path `assets/css/main.css` |
| 2 | Navbar logo `<img src>` | Same hardcoded Windows path as index.html | Changed to `assets/images/curriculum-vitae.png` |
| 3 | `<span class="navbar-brand-text">` | Unclosed `<span>` tag (same bug as index.html) | Added closing `</span>` |
| 4 | `<script src>` for script.js | Hardcoded Windows path `C:\Users\ADMIN\Desktop\resumebuilder\script.js` — script would not load at all | Changed to relative path `script.js` |
| 5 | `<script src>` for app.js | Hardcoded Windows path `C:\Users\ADMIN\Desktop\resumebuilder\app.js` — script would not load at all | Changed to relative path `app.js` |

---

### app.js & script.js
No logic errors were found. Both files are correct as-is.

### main.css
No errors found. File is correct as-is.

---

## File Structure After Fix

```
resume-builder/
├── index.html          ← fixed
├── resume.html         ← fixed
├── app.js              ← unchanged
├── script.js           ← unchanged
└── assets/
    ├── css/
    │   └── main.css    ← unchanged
    └── images/
        ├── curriculum-vitae.png
        ├── dublin-resume-templates.avif
        ├── visual.svg
        ├── feature-1.svg
        ├── feature-2.svg
        └── feature-3.svg
```

> **Note:** Place your original image files into `assets/images/` using the filenames listed above.
