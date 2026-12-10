# Anoop Janardhanan portfolio

A one-page portfolio. Everything you'd want to change is in the `SITE` block at the top of `index.html`.

## Put it online with GitHub Pages

1. On github.com, create a new **public** repository (for example `anoop-portfolio`). Leave it empty.
2. Click **uploading an existing file**, drag in everything from this folder (`index.html`, `README.md`, `.nojekyll` and the `img` folder), then click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two your site is live at `https://<your-username>.github.io/anoop-portfolio/`.

## Change text and links

Open `index.html` and edit the `SITE` block: name, intro, email, Behance, YouTube, skills, services and experience.

## Add a project

1. Put the images in `img/work/` (JPG, PNG or WebP, about 1600 px on the long side keeps the page fast).
2. Add a line to `projects` in the `SITE` block, for example:

```js
{ id: "newbrand", title: "New brand", group: "Branding & packaging", line: "Logo and packaging", media: "fan",
  images: ["img/work/newbrand-1.jpg", "img/work/newbrand-2.jpg", "img/work/newbrand-3.jpg"], tint: "#A2443E" },
```

- `media: "img"` shows one image (set `cover`), `"fan"` fans out the first three images, `"swap"` changes on hover.
- `featured: true` puts a project in the big top six.
- `group` must be one of the names in `groups`, so the filter buttons find it.

## Behance images

Projects marked `remote` show their extra images straight from Behance. They load on the live site. In the Claude preview only the covers show. If you delete or change a project on Behance, its images change here too.
