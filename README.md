# ocr

A single-page, browser-only tool that reads the front and back photos of an Italian identity card (carta d'identità) with OCR and fills an editable form with the extracted data. The UI is in Italian; the page heading is "Estrattore dati da Carta d'Identità (per Preventiva)".

Everything lives in one file, `index.html`: markup, CSS and JavaScript. There is no build step and no package manager.

## What it does

1. You select a photo of the front ("Fronte documento") and of the back ("Retro documento"). Both are required.
2. "Avvia OCR e estrazione dati" runs Tesseract.js on both images (languages `ita+eng`).
3. The recognised text is parsed with regular expressions and the form is filled in.
4. You review and correct the fields by hand. A JSON preview and a plain-text preview update as you type.
5. "Copia JSON" and "Copia testo" copy either preview to the clipboard (the text version is meant for emails or the Unilav / contract draft workflow).

Extracted fields: surname, name, place of birth, date of birth, sex, citizenship, codice fiscale, document number, issue date, expiry date, issuing municipality, residential address.

## Running it

Open `index.html` directly in a browser, or serve the folder locally:

    python3 -m http.server 8000

then visit http://localhost:8000/. On a phone the file inputs offer the camera (`capture="environment"`).

## Internet requirement

The page loads Tesseract.js from a CDN:

    https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js

so it needs internet access, and it will not work offline. With Tesseract.js's default settings the worker, WASM core and the `ita`/`eng` language data are also fetched from CDNs at runtime. The script tag has no Subresource Integrity (SRI) hash and pins only the major version (`@5`).

## How parsing works

`parseFromTexts(frontText, backText)` takes the raw OCR text of each side and returns an object with the fields above. It is purely regex based (helpers: `extractWithRegex`, `normalizeSpaces`):

- Most fields try a "label on one line, value on the next line" pattern on the front text first (for example `COGNOME` / `NOME`), then fall back to a `Label: value` pattern on the combined text.
- Dates are matched as `dd.mm.yyyy` or `dd/mm/yyyy`.
- Codice fiscale: the first 16-character match of the standard pattern (6 letters, 2 digits, letter, 2 digits, letter, 3 digits, letter), upper-cased. The check character is not validated.
- Document number: first a heuristic on the MRZ lines of the back (lines with many `<` characters), then the patterns `Carta d'identità n.` and `Numero documento`.
- Address: the line after "Indirizzo di residenza" on the back, else the first line starting with Via, Viale or Piazza.

`fillForm` writes the result into the inputs; `collectFormData` and `updatePreviews` build the JSON and text previews.

## Privacy

The images are read with `FileReader` and recognised inside the browser. The page does not upload them or the extracted data to any server of its own; the only network requests are loading Tesseract.js and its runtime assets, as described above. Identity documents are sensitive personal data: do not commit photos or extracted data to this repository, and be careful where you paste the copied output.

## Known limitations

- Regexes are tuned to a few layouts of the Italian paper and electronic (CIE) cards; other layouts or poor photos give empty or wrong fields. Always check the result.
- The MRZ-based document number extraction is explicitly a heuristic (fixed character offset).
- Name, place and similar fields only capture letters (including accented ones), apostrophes and spaces, so digits, hyphens and other punctuation end the match.
- Dates are kept as the text found on the card, not converted to another format.
- Codice fiscale is not validated or cross-checked against the other fields.
- Both sides are required; there is no single-sided mode.
- OCR of two images runs in parallel, which can be slow or memory-heavy on low-end phones.
- No automated tests.

## Roadmap

- Self-host Tesseract.js (worker, core and language data) so the tool works offline, and pin the script with an SRI hash.
- Add tests for `parseFromTexts` using synthetic OCR text samples (no real documents).
- Validate the codice fiscale (check character, and consistency with name, sex and birth data).
