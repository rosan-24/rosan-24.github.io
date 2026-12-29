# Mariya Rosan S, resume website

A single-page resume with a live binary clock, a skills filter, project cards and a photo gallery.

## Put it on GitHub Pages

1. On GitHub, create a new repository. Naming it `rosan-24.github.io` gives you the address `https://rosan-24.github.io`.
2. Upload `index.html` and the whole `images` folder. Keep them together.
3. Open the repository's Settings, choose Pages, set the source to "Deploy from a branch", pick the `main` branch and the root folder, then save.
4. Wait a minute or two. Your site appears at the address shown on that page.

## Add more photos

1. Copy the photo into the `images` folder (JPG, ideally under 1 MB).
2. Open `index.html` and find the list that starts with `var PHOTOS = [`.
3. Add one line, for example:

```js
{ src: 'images/my-photo.jpg', caption: 'Short title', alt: 'One sentence describing the photo.' },
```

Remove the location data from photos before you upload them, since the repository is public.
