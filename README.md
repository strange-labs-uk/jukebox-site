# Jukebox Site

The marketing page for [My Jukebox](https://github.com/strange-labs-uk/jukebox), served at **myjukebox.app**. `www.myjukebox.app` redirects to the apex, and the app itself is a separate deployment at **play.myjukebox.app**.

Plain HTML and CSS, no build step and no tests. Palette and typography are lifted from the app's own theme (`client/src/styles/theme.css` in the jukebox repo) so the two read as one product. They are a copy, so the app's colours moving will not move these; the values were last checked against the app's dark block on 2026-12-07.

The page is dark only. The app's gold is split into a fill and an ink role because the two diverge under its light palette, but here they are the same value, so there is one `--gold`. Anything sitting on a gold fill still takes `--on-gold`.

## Structure

```
index.html       # the whole page
css/main.css     # styles
img/             # screenshots
CNAME            # custom domain for GitHub Pages
```

## Development

The stylesheet is referenced by an absolute path, so serve the directory rather than opening the file:

```sh
python3 -m http.server 8000
```

Then <http://localhost:8000>.

## Things that are easy to break

**Sections are hidden only when scripting is on.** The `<head>` adds a `js` class before first paint and the reveal styles are scoped to it, so a page with no JavaScript shows everything instead of staying blank. Keep that scoping if you touch the reveal.

**Gold is two tokens and mixing them up is invisible in dark mode.** `--gold` fills a shape, `--gold-ink` is what gold is drawn as. They hold the same value in dark and diverge in light, where `#f4a100` is 1.96:1 on cream and can never be text, a border or an icon. Only two rules should ever use bare `--gold`, both `background`. Everything drawn takes `--gold-ink`.

**The theme follows the app's model exactly.** Dark is the base on `:root`, light sets `data-theme="light"`, the choice lives in `localStorage` under `jb:theme`, and a script in the `<head>` applies it before first paint so a light visitor never sees a dark frame. The two cannot share a choice, because the page and the app are different origins. Changing the default to follow `prefers-color-scheme` is a one-line change in that script.

**The hero phone is trimmed and re-encoded, so re-exports need the same treatment.** The source was 935x879 with the phone occupying 470x653 of it and the rest transparent, which made it render small and size unpredictably. It is cropped to the phone and kept lossy, because re-encoding an already-lossy WebP losslessly tripled it to 119KB. The crop costs 38.4 dB PSNR against the source, which is imperceptible on a soft render but is generation loss, so re-crop from the original rather than from `img/hero.webp`. At 470px wide it is only about 1.5x the size it renders at; a 2x export would let the phone sit larger without going soft.

**The screenshots are lossless WebP, not PNG.** They were converted from 810x1800 PNG captures and verified pixel-identical, which took 452KB down to 121KB. Keep the intrinsic size at roughly 3x the 17rem they render at, keep `width` and `height` on the tag so the layout does not jump, and keep the CSS `aspect-ratio` matching the capture or they will crop.

**Premium does not include song search.** It is the four remaining prompt categories, hosting a room, full game history and favourites, for £4.99 once. The app's own terms still list search in clause 4.2, which is a defect tracked on the jukebox repo as #639 — do not copy that wording here.

## Deployment

GitHub Pages, from the default branch root. Pushing to `main` publishes.

A Pages certificate reporting `null` is stuck rather than slow: `authorization_pending` means provisioning is running, `null` means it never started. Unsetting and re-setting the custom domain triggers a fresh request.
