# Fonts in this folder

- `Manrope-ExtraBold.ttf` - the wordmark font shipped with the original
  rbxcache. See `Manrope-OFL.txt`.
- `jp-font.ttf` - **not stored in this repository.** The release workflow
  downloads it before building: M PLUS 1p Regular from the google/fonts
  repository (https://github.com/google/fonts/tree/main/ofl/mplus1p),
  licensed under the SIL Open Font License 1.1. It is embedded into the
  binary by `src/gui.rs` so the Japanese UI renders correctly. For a local
  build, save that file as `assets/jp-font.ttf` first.
