# buyer-safety-server (Express server)

Profile photos on classifieds are often stolen. A quick check takes a minute.

| | |
|---|---|
| Kind | Express server |
| Widgets | AI and deepfake detector widget |
| Audience | second-hand marketplace buyers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- [ ] `npm install`
- [ ] `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Behaviour

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Limits

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

## Links

- FaceOnLive runs a hosted face search at https://faceonlive.com/face-search-online/ if you want a ready-made service.
- A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
