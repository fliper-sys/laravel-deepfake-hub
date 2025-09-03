# laravel-deepfake-hub (Laravel package)

What deepfakes are, how to spot them, and a detector you can try on any image.

## Before you publish

- [ ] You replaced `YOURCODE` with your referral code
- [ ] The page tells visitors to use their own photos or have permission
- [ ] You read the provider's terms

## Setup

1. `composer require` this package (or add it as a path repository).
2. Set `FACESEEK_REF` in `.env`.
3. Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Check it works

- [ ] The widget renders
- [ ] The "Powered by FaceSeek" line is visible
- [ ] Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.

## More

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
