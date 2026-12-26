# Mistral Pixel Icons

`poinncare/mistral-pixel-icons` is an unofficial archive of **Mistral AI pixel icons** and model emblems in transparent SVG and WebP, with animated pixel cats in GIF.

![Animated Mistral pixel cat](source/cats/cat-chilling-black.gif)

## Gallery

Browse all 81 sprites below, with the 22 additions from December 2026 first. Open the [icon files](source/), browse the [animated pixel cats](source/cats/), or [download the complete archive](https://github.com/poinncare/mistral-pixel-icons/archive/refs/heads/main.zip).

![Gallery of all 81 Mistral pixel sprites, with still frames for the animated cats](showcase/sprite-gallery.png)

### Model icons

The collection includes [Mistral 5 Nano](source/Icon-Model-Mistral-5-Nano.svg), [Mistral 5 Flash](source/Icon-Model-Mistral-5-Flash.svg), [Mistral Large 4](source/Icon-Model-Large-4.svg), [Codestral](source/Icon-Model-Codestral.svg), [Voxtral TTS](source/Icon-Model-Voxtral-TTS.svg), [Clipstral](source/Icon-Model-Clipstral.svg), and [Timestral](source/Icon-Model-Timestral.svg).

## Library layout

| Folder | Contents |
| --- | --- |
| [`source/`](source) | Transparent SVG and WebP sprites |
| [`source/cats/`](source/cats) | Animated transparent pixel cats in GIF |
| [`showcase/`](showcase) | Transparent preview of the full library, including a still frame from each GIF |
| [`metadata/`](metadata) | Sources, SHA-256 hashes, and provenance |

## Quality policy

- Every retained image is a standalone transparent sprite or animation.
- Website screenshots, UI captures, hero images, card thumbnails, and opaque-background imagery are excluded.
- The library keeps one file per design and checks for duplicates by checksum and appearance.
- SVG sprites with visible seams use `shape-rendering="crispEdges"` to keep pixel edges sharp when scaled.
- `source/` is the canonical asset directory; it contains no generated duplicates.

## Quick use

```html
<img class="pixel-sprite" src="source/Icon-Model-Small.svg" alt="Mistral pixel flower sprite" width="112" height="112" />
```

```css
.pixel-sprite {
  image-rendering: pixelated;
}
```

## Source and provenance

Assets were collected from public pages on [mistral.ai](https://mistral.ai/) on 24 June and 26 December 2026, including the [Mistral brand page](https://mistral.ai/brand/). Both manifests list the source URL, referring pages, SHA-256, and byte size for each archived file. The `source_sha256` field records the original checksum when an SVG rendering setting was changed. See [`metadata/manifest.csv`](metadata/manifest.csv) or [`metadata/manifest.json`](metadata/manifest.json).

## Important notice

This is an **unofficial, community-maintained archive**. Mistral AI names, logos, icons, artwork, and trademarks belong to Mistral AI and their respective owners. This repository does not grant any license or imply endorsement, partnership, or affiliation. Review the [official Mistral brand guidance](https://mistral.ai/brand/) before using these assets in a product, publication, or commercial work.
