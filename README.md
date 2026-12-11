# PDF Stamp

**Watermarks, headers, footers, page numbers and Bates numbers for your PDFs. Free, private, and it works offline.**

👉 **Use it now: [instantsolverlab.github.io/pdf-stamp](https://instantsolverlab.github.io/pdf-stamp/)**

PDF Stamp is a single web page that stamps one PDF or a whole batch, right in your browser. There's nothing to install, no account to create and nothing to pay. Your files are never uploaded: all the work happens on your own computer.

<!-- Video tutorial: add your link here, e.g. [Watch the 4-minute tutorial](https://...) -->

---

## Features

- **Watermarks**
  - Type your own text or pick a preset: Confidential, Draft, Copy, Sample, Do Not Copy, Approved, Paid, Void or For Review.
  - Choose the font, the size (or leave it on Auto to fit the page) and the colour.
  - Set the angle (corner to corner, flat, 45°, −45° or up the side) and where it sits on the page.
  - Make it as faint as you like with the see-through slider.
  - Repeat it across the whole page, or put it behind the page content so it never covers the text.
  - Use a picture or logo (PNG or JPG) instead of text, and set its size.
- **Headers and footers**
  - Six slots: left, centre and right, at the top and at the bottom of the page.
  - Live tags fill themselves in for each page: `{page}`, `{pages}`, `{file}`, `{date}` and `{time}`.
  - Can swap left and right on even pages for double-sided printing.
- **Page numbers**
  - Put them in any corner or centre.
  - Styles: `3`, `Page 3`, `Page 3 of 12`, `3 / 12`, `- 3 -`, `iii` or `III`.
  - Start counting at any number.
- **Bates numbers** (for legal work)
  - Set the prefix, the starting number, the number of digits and an optional suffix (e.g. `HP000001`).
  - Numbers carry on from one file to the next in the order of your file list.
  - The app shows the last number before you start.
- **Batch stamping**
  - Add as many PDFs as you like and stamp them all with the same settings.
  - One file downloads as a PDF; several download together as one zip.
- **Page control**
  - Stamp all pages, all but the first, odd pages, even pages, or a custom range such as `1-3, 5, 8-`.
  - Leave the cover page clean.
- **Live preview**
  - See every change on the page before you download, page by page and file by file.
- **Other languages and alphabets**
  - Load your own `.ttf` or `.otf` font file for text in other alphabets.
- **Remembers your settings**
  - Your choices are saved in your browser, so they're ready next time. *Reset all settings* starts you over.

## How to use it

1. Open **[instantsolverlab.github.io/pdf-stamp](https://instantsolverlab.github.io/pdf-stamp/)**.
2. Drag your PDFs onto the page, or click **Choose PDFs**.
3. Turn on what you need: **Watermark**, **Header and footer**, **Page numbers** and/or **Bates numbers**. Watch the preview update as you go.
4. Under **Text style and pages**, adjust the font, size, colour and distance from the edge, and choose which pages to stamp.
5. Click **Download stamped PDF**, or **Stamp N PDFs** if you added several files.

Your originals are never changed. You get new copies with `stamped` added to the name (for example `Service Agreement stamped.pdf`), and a batch comes as `Stamped PDFs.zip`.

### Header and footer tags

| Tag | Becomes |
|---|---|
| `{page}` | The current page number |
| `{pages}` | The total number of pages |
| `{file}` | The file name, without `.pdf` |
| `{date}` | Today's date |
| `{time}` | The current time |

Example: `Harbor & Pine LLP — {file}` in the top-left slot and `{date}` in the top-right slot.

## Use it offline

Once the page has loaded, it doesn't need the internet: you can disconnect and keep working.

To keep your own copy:

1. Open the page and press **Ctrl + S** (Windows/Linux) or **⌘ + S** (Mac).
2. Save it as **Webpage, HTML Only**.
3. Open the saved file in your browser any time, even with no connection.

The page carries everything it needs inside one HTML file, so there are no other files to download and no setup.

### For developers

You can also clone the repo and open the HTML file directly:

```bash
git clone https://github.com/instantsolverlab/pdf-stamp.git
cd pdf-stamp
# then open index.html in your browser
```

There is no build step and no server. The page makes no network requests, and its Content Security Policy blocks them.

## Privacy

- Your PDFs never leave your computer. Nothing is uploaded, logged or tracked.
- Your settings are stored only in your own browser's local storage.

## Good to know

- **Password-protected PDFs** can't be opened. Remove the password first, then add the file again.
- **Scanned documents:** a watermark placed *behind the page content* can be hidden by the scanned image, so keep it in front for scans.
- Works in current desktop versions of Chrome, Edge, Firefox and Safari.

## Built with

- [pdf-lib](https://github.com/Hopding/pdf-lib) to write the stamps into the PDF
- [PDF.js](https://github.com/mozilla/pdf.js) to render the live preview
- [pako](https://github.com/nodeca/pako) for compression

All of them are bundled into the page, so nothing is loaded from the internet.

## License

[MIT](LICENSE). Free to use, change and share.
