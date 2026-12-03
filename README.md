# btxdevs.github.io

Static site for btxdevs apps, served by GitHub Pages from the repository `btxdevs/btxdevs.github.io`
(branch `main`, root folder). No build step: edit the HTML and push.

| Path | What |
|---|---|
| `/` | Home: list of apps |
| `/audio-compressor/` | M4A Audio Compressor page |
| `/audio-compressor/privacy/` | Privacy policy (linked from the app's About screen and the Play listings) |
| `/audio-compressor/terms/` | Terms and conditions |
| `/ai-image-upscaler/` | AI Image Upscaler page (indigo accent set per page in a `<style>` block) |
| `/ai-image-upscaler/privacy/`, `/ai-image-upscaler/terms/` | Its privacy policy and terms (linked from the app's About screen and the Play listing) |
| `/fg-player/` | FG Player page (sky-blue accent set per page in a `<style>` block) |
| `/fg-player/privacy/`, `/fg-player/terms/` | Its privacy policy and terms (linked from the app's About screen) |
| `/voicelet/` | Voicelet page (violet accent set per page in a `<style>` block) |
| `/voicelet/privacy/`, `/voicelet/terms/` | Its privacy policy and terms (linked from the app's Settings and the Play listing) |
| `/m4a-ac-privacy-policy.html`, `/m4a-ac-terms-conditions.html` | Redirects for the links in app versions 1.x — keep them |
| `/app-ads.txt` | AdMob publisher verification (pub-4325112874268124) |

To add an app: copy `audio-compressor/` to a new folder, adapt the texts, add a card to `index.html` and the
URLs to `sitemap.xml`.

When the privacy policy or terms change, update the "Effective" date on the page.

## Look and fonts

Style carried over from the old site: Audiowide for the "BTXDEVS" wordmark, Lato for text, Montserrat for
headings, light page with a dark header and footer. The accent is the app's teal (`--accent` in
`assets/style.css`); light and dark mode follow the visitor's system setting.

All fonts are self-hosted in `assets/fonts/` (SIL Open Font License), so visiting the site sends no
request to Google Fonts. Audiowide comes from the old site; Lato and Montserrat (Latin subset) from
Fontsource. The Google Play badge is Google's official artwork; use it unmodified.
