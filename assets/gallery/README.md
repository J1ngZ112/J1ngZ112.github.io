# Gallery photos

Put source photos for the gallery in this folder (`assets/gallery/`).

Use paths like `gallery/my-photo.jpg` in `content/page/gallery/index.md` (match filename case exactly for Linux CI):

```yaml
image: "gallery/my-photo.jpg"
```

Hugo Image Processing automatically auto-orients EXIF rotation, strips redundant metadata, and generates responsive WebP thumbnails (`480w` / `800w` / `1200w`) plus a `2400px` WebP lightbox image at build time; raw files in `assets/gallery/` are not copied directly into `public/`.

Supported formats include JPG, JPEG, PNG, and WebP. HEIC/HEIF is not recommended because Chrome and Firefox may not display it. On macOS, convert a HEIC photo before adding it to the gallery:

```sh
sips -s format jpeg my-photo.HEIC --out my-photo.jpg
```

Then reference the converted file in `content/page/gallery/index.md`:

```yaml
image: "gallery/my-photo.jpg"
```
