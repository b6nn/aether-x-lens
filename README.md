# Aether X Lens Dirt Texture Pack

Optional 74-image Lens Dirt and bokeh texture pack used by Aether X.

The repository provides two resolutions of every texture:

- `aether x lens/`: original 5184x3456 JPEG files used by the effect runtime.
- `thumbnails/`: lightweight 320x213 JPEG previews intended for app grids.
- `manifest.json`: stable mapping between originals and previews, including byte sizes and SHA-256 hashes.

## Repository layout

```text
aether x lens/             Original 5K runtime textures
thumbnails/                Small UI preview textures
manifest.json              Machine-readable pack index
NOTICE.md                  Source and attribution information
RELEASE_NOTES.md           Pack changes
```

`aether x lens/` retains its original name for compatibility with existing Aether X App versions.

## App integration

Consumers should download `manifest.json`, validate `texture_count`, then use each entry's:

- `raw_path` for installation and runtime rendering.
- `thumbnail_path` for UI previews only.
- `raw_sha256` and `thumbnail_sha256` for integrity checks.

Manifest URL:

```text
https://raw.githubusercontent.com/harunyetimogullari-jpg/aether-x-lens/main/manifest.json
```

Do not decode the 5K originals to render a texture browser. The complete thumbnail set is about 0.63 MB on disk and is designed to remain cached by the UI.

## Credits

Original texture pack created by Narcoshade and published as “Free Bokeh & Lens Dirt Textures”:

https://sfx.thelazy.net/games/preset/10204/

See [NOTICE.md](NOTICE.md) before redistributing or repackaging these files.
