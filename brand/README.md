# Rendyz brand assets

Source of truth is `icon-mark.svg` — every other file here is derived from
the same 64×64 grid (badge `rx=16`, ticket `rx=7`, pulse stroke `#2563EB`
`stroke-width=3`). Edit the mark in one place and re-derive the rest if it
ever changes.

| File | Use |
|---|---|
| `icon-mark.svg` | Full-color mark. App icon source, PWA/apple-touch icon, general use. |
| `favicon.svg` | Simplified checkmark-in-badge. Browser tab only — the pulse detail in `icon-mark.svg` disappears at 16px. |
| `icon-glyph-white.svg` | Glyph with no badge, transparent background. Android adaptive-icon foreground; also for placing the mark on a blue/photo surface without a box-in-a-box look. |
| `adaptive-icon-background.svg` | Flat blue field. Android adaptive-icon background, paired with `icon-glyph-white.svg`. |
| `wordmark-horizontal.svg` | Icon + "Rendyz" side by side. |
| `wordmark-stacked.svg` | Icon above "Rendyz". Splash screens, store listings. |

Colors: badge gradient `#3B82F6 → #1D4ED8`, pulse/wordmark accent `#2563EB`,
dark text `#0F172A`. Wordmark font is Inter (already loaded on the site via
Google Fonts); outline it before using these files in a tool that can't
resolve web fonts.

## Generating the mobile app icons

The Flutter app (repo root `pubspec.yaml`) doesn't have a way to rasterize
SVG → the mipmap/App Store PNG sizes from this session, so wire it up with
[`flutter_launcher_icons`](https://pub.dev/packages/flutter_launcher_icons)
instead of hand-exporting sizes:

1. Export `icon-mark.svg` and `icon-glyph-white.svg` to PNG once (any
   browser: open the file, screenshot, or use a free SVG→PNG converter) at
   1024×1024.
2. Add to `pubspec.yaml`:

   ```yaml
   dev_dependencies:
     flutter_launcher_icons: ^0.14.0

   flutter_launcher_icons:
     android: true
     ios: true
     image_path: "assets/brand/icon-mark-1024.png"
     adaptive_icon_background: "#2563EB"
     adaptive_icon_foreground: "assets/brand/icon-glyph-white-1024.png"
     min_sdk_android: 21
   ```
3. `flutter pub get && dart run flutter_launcher_icons`

That generates every Android mipmap density, the adaptive-icon XML, and the
iOS `AppIcon.appiconset` in one pass — no manual per-size export needed.
