# Photo and Signature Resizer

A free tool that makes your photo, signature and documents fit Indian exam and government forms.

Everything happens on your own phone or computer. **Your files are never uploaded anywhere.**

## What you can do

**1. Resize a photo or signature**

Pick the form you are filling. The tool sets the right size for you and saves a JPG you can upload.

| Form | What it prepares |
|---|---|
| IBPS (PO, Clerk, RRB) | Photograph, signature, left thumb impression, handwritten declaration |
| SSC (CGL, CHSL, MTS, GD) | Signature |
| UPSC | Photograph, signature |
| NTA (JEE Main, NEET UG) | Photograph, signature |
| PAN (Protean / NSDL) | Photograph, signature |
| Any other form | Under 20, 50, 100, 200 or 500 KB, with any pixel size you type |

**2. Hide ID digits**

Draw black boxes over the first 8 digits of your Aadhaar number, or over any part of an ID, before you share a copy.

**3. Make one PDF**

Join photos and PDFs into a single PDF and keep it under the size limit your form asks for.

## How to use it

1. Open `index.html` in any browser (Chrome, Safari, Firefox, Edge).
2. Choose the tool you need at the top.
3. Follow steps 1, 2 and 3 on the page.

There is nothing to install and no account to create.

## Please check the sizes before you upload

The sizes in the form list were collected from published guides in December 2026, not from the official notices. Authorities change these rules with each new notification.

Always check the instructions on your own form. You can change every number in the tool.

This is an independent tool. It is not connected to any government body or exam authority.

## For developers

- The whole tool is one file, `index.html`. There is no build step and no server.
- The PDF tool loads [pdf-lib](https://pdf-lib.js.org/) from cdnjs. Everything else is plain JavaScript.
- Form sizes are in the `PRESETS` list in `index.html`. To add a form, add an entry there.
- To put it online with GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / root**.
