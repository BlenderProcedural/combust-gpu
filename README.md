# Combust GPU: product page

The product page and documentation for **Combust GPU**, real-time smoke, fire and explosions for Blender 4.5+: the
simulation runs on the GPU, live in the viewport, with 169 presets, one-click look presets, OpenVDB bakes for Cycles and
EEVEE, and sprite sheets with 16 passes.

This repository holds only the description, the media and the docs. The add-on itself is sold on Superhive and is not
included here.

- Product page: `index.html`, at https://blenderprocedural.github.io/combust-gpu/
- Documentation: `docs.html`, at https://blenderprocedural.github.io/combust-gpu/docs.html
- `release.js`: the version and the zip name both pages show. It is the one place to change them at upload.
- `images/`: the video posters, the sprite sheet images, the logo (`combust-gpu-logo.svg` and `.png`) and the share
  image; `media/`: the feature loops (MP4 for the page, GIF for the plain-HTML description)
- `previews/`: the add-on's own gallery preview of every preset, one WEBP strip of frames per preset (192 x 160 a
  frame), which the page plays at the gallery's 10 frames a second; each loads as it scrolls into view
- `embed-preview.html`: the store's description column at 832 px, 609 px and phone width, and the inline fallback
- Every loop and still is the add-on drawing in Blender's own viewport, or its own sprite export
- Barlow and Barlow Condensed load from Google Fonts (SIL Open Font License). The YouTube player loads only when a
  visitor presses play, in its privacy-enhanced mode

## Embedding

Inside an iframe the page scales with the frame's width (the whole layout is in `rem`, and `1rem` is 1/52 of the frame
width; its hairlines are outlines and inset shadows, which take no space), so its height is a fixed multiple of its
width. The `aspect-ratio` style keeps the iframe exactly as tall as the page at any column width; `height` is only a
fallback. Links to other pages open in a new tab, and the page posts its height to the parent as
`{type: "combustgpu-height", height}`.

```html
<iframe src="https://blenderprocedural.github.io/combust-gpu/" title="Combust GPU" width="100%" height="HEIGHT" frameborder="0"
  allowfullscreen style="width:100%;height:auto;aspect-ratio:832/HEIGHT;border:0;display:block"></iframe>
```

`HEIGHT` is the page height at 832 px (see `superhive/listing/description_iframe.html` in the add-on project for the
measured value). Add `?embed=1` to the URL to preview the scaled layout outside an iframe.

## License

All renders, videos, text and code in this repository are © Blender Procedural. All rights reserved.
