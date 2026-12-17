# assets/ — local copies of public intelligentaudit.com marketing images

Expected files (populated by `../tools/fetch-assets.ps1`, which also writes `manifest.json`):

- `farbi-hero-2.png`
- `automate-issue-identification-4x.png`
- `instant-discrepancy.png`
- `automated-disputes.png`
- `accurate-carrier-4x-2.png`
- `sustainable-shipping.png`
- `explainable-data.png`
- `proactive-alerts.png` (downloaded from the CDN's `proactive-alerts-p-500.png`)
- `yosi-clip-1-question-time-frame.gif`
- `yosi-clip-2-month-to-date-answer.gif`
- `yosi-clip-3-accessorial-breakdown.gif`

All files are publicly available marketing material from intelligentaudit.com (current product; not
a behind-login screenshot; not Dustin's own build). Source pages and CDN URLs are listed in
`../README.md` and in the `fetch-assets.ps1` manifest.

If a file is missing, `index.html` falls back to the public CDN URL and then to an attributed
placeholder card. Run the script from the repository root while online:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File demos/intelligent-audit-concept/tools/fetch-assets.ps1
```
