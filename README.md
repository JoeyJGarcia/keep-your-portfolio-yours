# keep-your-portfolio-yours

**Version 0.1.0** | A working starting point rather than a finished product.

Fake agencies reuse models' pictures. Check where yours are being used.

### In this version

- static HTML page with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

### Run

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Related: https://faceonlive.com/face-search-online/ (FaceOnLive face search online).

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
