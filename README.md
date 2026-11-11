# buyer-safety-blade (Laravel package)

**Version 0.1.0** | Small and still changing.

Profile photos on classifieds are often stolen. A quick check takes a minute.

### In this version

- Laravel package with the ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Blade component version
- Publishable config
- Pest tests

### Run

- `composer require` this package (or add it as a path repository).
- Set `FACESEEK_REF` in `.env`.
- Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

### Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
