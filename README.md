# Maison de la Fork Holiday Post Preview

An Instagram-style preview of the 10-slide Christmas carousel (A Maison Christmas), for sharing with the client.

- **Desktop** view: Instagram's desktop post layout (media left, caption and comments right).
- **Phone** view: Instagram's mobile feed card. Phones always get this view.
- Swipe or use the arrows / keyboard arrow keys to change slides. Double-click a slide to like it.
  Videos play muted; the speaker button turns sound on.

## Put it on GitHub Pages

1. Create a new repository and upload everything in this folder (`index.html`, `media/`, `README.md`).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute the page is live at `https://<your-username>.github.io/<repository-name>/`.

## Change the content

Open `index.html` and edit the `POST` block near the top of the `<script>`:
username, verified tick, avatar, likes, caption, and the list of slides.
Each slide has one or more `versions`; a slide with two shows a small **A / B** switch in the top-left corner of the photo
(slides 1, 5 and 8 have a B version). Each version can also have a `raw` file, the same photo without the final edit;
the **Final / Raw** switch next to it changes every slide at once and is remembered in that browser.

Files in `media/`: `slide01.jpg` … `slide10.jpg` (final), `slide01_raw.jpg` … (raw), and `slide01b.jpg`, `slide01b_raw.jpg` etc. for B versions.
Put new files in `media/`. Videos should be H.264 MP4, 1080 × 1440, ideally under 15 MB each.
