# Reading a scanned book quickly

Read this only when you are about to go through a scanned book page by page.

Read a book page by page only when no index covers it. If the book has its own index or alphabet volume, start there.

A book of 500 pages can be skimmed in minutes by drawing the same strip of many pages on one sheet. This needs a browser tool that runs JavaScript.

Open `https://mozilla.github.io/pdf.js/web/viewer.html`, then run this once. It downloads only the pages you view, so files over 1 GB work.

```js
window.openBook = url => { window.book = null; window.bookState = 'loading'; window.wanted = url;
  const lib = 'https://mozilla.github.io/pdf.js/web/';
  pdfjsLib.getDocument({url, disableAutoFetch: true, disableStream: true, rangeChunkSize: 1048576,
    wasmUrl: lib + 'wasm/', cMapUrl: lib + 'cmaps/'}).promise
    .then(d => { if (wanted === url) { window.book = d; window.bookState = 'ready, ' + d.numPages + ' pages'; } })
    .catch(e => { if (wanted === url) window.bookState = 'error: ' + e.message; }); };
// crop = [left, top, width, height] as fractions of the page
window.sheet = async (pages, crop = [0, 0, 1, 1], cols = 5, cellW = 600) => {
  const o = document.getElementById('sheet') ||
    document.body.appendChild(Object.assign(document.createElement('canvas'), {id: 'sheet'}));
  o.style.cssText = 'position:fixed;left:0;top:0;z-index:99999;background:#fff;width:' + innerWidth + 'px';
  const cells = await Promise.all(pages.map(async p => {
    const page = await book.getPage(p), w = page.getViewport({scale: 1}).width;
    const v = page.getViewport({scale: cellW / (crop[2] * w)});
    const c = Object.assign(document.createElement('canvas'), {width: v.width, height: v.height});
    await page.render({canvasContext: c.getContext('2d'), viewport: v}).promise;
    page.cleanup(); return c; }));
  const rowH = [];
  cells.forEach((c, i) => { const r = Math.floor(i / cols);
    rowH[r] = Math.max(rowH[r] || 0, Math.ceil(c.height * crop[3])); });
  o.width = cols * cellW; o.height = rowH.reduce((a, b) => a + b, 0);
  const x = o.getContext('2d'); x.font = '24px sans-serif'; x.fillStyle = 'red';
  cells.forEach((c, i) => {
    const X = (i % cols) * cellW, Y = rowH.slice(0, Math.floor(i / cols)).reduce((a, b) => a + b, 0);
    x.drawImage(c, crop[0] * c.width, crop[1] * c.height, crop[2] * c.width, crop[3] * c.height,
      X, Y, cellW, crop[3] * c.height);
    x.fillText(pages[i], X + 4, Y + 24); });
  return [o.width, o.height]; };
window.range = (a, b, step = 1) => { const r = []; for (let i = a; i <= b; i += step) r.push(i); return r; };
```

You need a direct link to a PDF on a site that lets other pages load its files. Wikimedia Commons does (`https://upload.wikimedia.org/…pdf`), and that is where we used it. Many archives do not, and some forbid it, so read the terms first. Then:

1. `openBook('<link>')`, then read `bookState` until it says ready.
2. `await sheet(range(1, 100, 9), [0, 0, 1, 1], 6)` and take a screenshot, to see where the names are and which pages are fronts.
3. `await sheet(range(3, 99, 2), [0, 0.3, 1, 0.32])` for the strip with the names, about 50 records at a time, with a screenshot after each.
4. Open every possible match and every faint record alone, at full size: `await sheet([204], [0, 0, 1, 1], 1, 1500)`.

## What goes wrong

- Front and back pages swap places part-way through a book, and forms change. Repeat step 2 for each part of the book.
- More than five columns makes handwriting unreadable. Skimming catches a surname, not a doubtful one.
- In marriage books read the bride's column too. A relative may be the bride.
- If pages come out blank or letters are missing, check that the `wasmUrl` and `cMapUrl` folders in the code still exist.
- In our browser tool one call had to finish within about 45 seconds. When the site is slow, start the drawing without waiting, `window.done = false; sheet([12]).then(() => window.done = true)`, and take the screenshot once `done` is true. Start the next drawing only after that, because a late one covers the newer one.
- Log which pages were viewed and that they were skimmed, since a single entry can be missed.

## Without such a browser

For a file on Commons, `https://commons.wikimedia.org/w/thumb.php?f=<file name>&page=<n>&width=1200` gives one page at a time. Go slowly: we got about 20 pages before the site answered 429. If a site answers 403 or 429 or shows a CAPTCHA, stop using it and tell the person. Do not work around it.
