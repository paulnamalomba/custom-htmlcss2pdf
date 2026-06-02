# Enterprise HTML-to-PDF Generation System

A lightweight, modular, and high-performance alternative to LaTeX. This system leverages HTML5 and advanced CSS Paged Media (`@page` rules) to generate production-ready A4 PDF documents with pixel-perfect typography directly from a PC.

## Project Structure

- **`code/style.css`**: The global styling blueprint. Contains A4 page geometry, Poppins font configuration, running headers/footers (`@page` rules), table matrices, and callout styles.
- **`code/cover.html`**: The cover page module. Hard-resets margins and features a placeholder for your cover graphic.
- **`code/toc.html`**: Table of contents module featuring CSS flex dot-leaders for professional typesetting.
- **`code/section-template.html`**: A reusable chapter/content blueprint demonstrating headings, body copy, matrices, and callouts.
- **`assets/`**: Directory for images. **Action required:** Place a graphic named `cover-accent.png` in here for the cover page.

---

## Document Assembly (The "LaTeX" Approach)

Unlike web browsers, PDF generation requires a single continuous document flow to calculate page breaks, headers, and footers correctly. 

Create a **`main.html`** file to act as your "compiler" (similar to a `main.tex` file). Copy the modular components into the `<body>` of this master file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Compiled Proposal</title>
  <link rel="stylesheet" href="style.css">
  <!-- IMPORTANT: Paged.js polyfill interprets advanced @page rules in Chrome -->
  <script src="https://unpkg.com/pagedjs/dist/paged.polyfill.js"></script>
</head>
<body>
  
  <!-- 1. COVER PAGE -->
  <!-- Paste cover.html contents here -->

  <!-- 2. TABLE OF CONTENTS -->
  <div class="page-break"></div>
  <!-- Paste toc.html contents here -->

  <!-- 3. SECTIONS / CHAPTERS -->
  <div class="page-break"></div>
  <!-- Paste section-template.html contents here -->

</body>
</html>
```

---

## Build Instructions (Generating the PDF)

Standard Chrome/Safari print dialogs naturally ignore advanced CSS Paged Media rules (like `@top-right` string-sets for headers and CSS page number counters). To properly compile the PDF with all features, you have two options:

### Option A: Direct Browser Print with Paged.js (Recommended & Easiest)

Because the `main.html` template snippet above includes the **Paged.js** polyfill script, it will automatically calculate pagination, headers, and footers directly in the browser!

1. Open your assembled `main.html` in **Google Chrome**.
2. Wait a second for Paged.js to parse the CSS and render the pages on-screen (you will see the actual A4 pages laid out on your screen with generated headers and footers).
3. Press `Cmd + P` (Print).
4. Set **Destination** to `Save as PDF`.
5. Expand **More Settings**:
   - **Paper size**: `A4`
   - **Margins**: `None` *(Crucial! The CSS handles the margins)*
   - **Options**: Check `Background graphics`
   - **Options**: Uncheck `Headers and footers` *(Chrome's default headers will clash with our custom CSS headers)*
6. Click **Save**.

### Option B: Automated CLI Build

If you prefer a pure terminal workflow (LaTeX style), use the Paged.js CLI:

#### Install the CLI globally via Node.js

```bash
npm install -g pagedjs-cli
```

#### Run the compiler on your master file

```bash
pagedjs-cli main.html -o output_proposal.pdf
```

---

## Authoring Content & Assets

- **Cover Image:** Ensure you have an image at `./assets/cover-accent.png`. If it's missing, the `onerror` script handles it by gracefully hiding the broken image icon, leaving a solid primary-colored block.
- **Page Breaks:** Use `<div class="page-break"></div>` to force a new page.
- **Avoiding Awkward Breaks:** Wrap tables, images, or callouts in `<div class="avoid-break"></div>` to prevent them from being split across two pages.
- **Dynamic Headers:** Whenever you use an `<h1>` tag, the CSS automatically grabs the text and places it in the top-right running header of the subsequent pages (`string-set: section-title content(text);`).