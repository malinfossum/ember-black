# Development

How to change and rebuild the themes. What they look like and how to install them is in the [README](../README.md).

## Build

Ember Black is the source of truth. Ink and Slate are generated from it:

```bash
npm run build
```

Edit `themes/ember-black-color-theme.json`, re-run the build, and commit all three theme files. Never hand-edit `themes/ember-ink-color-theme.json` or `themes/ember-slate-color-theme.json`. They are overwritten.

The build needs Node and has no dependencies to install. It writes LF line endings, so on Windows git can list the two generated files as changed when nothing else differs.

## How a variant is made

Each variant is two numbers in `tools/build-variants.mjs`: a canvas level and a channel tint. Everything else is derived: every gray is re-found on the new canvas at the same contrast ratio it held against black, and the dim tokens are scaled in linear-light space so they keep their calibrated dimness.

## Other files

- `preview/`: the screenshots in the README and the sample files behind them.
- `icon.png`: artwork, not a build output. Nothing in the build touches it.

[Ward](https://github.com/malinfossum/ward) runs the checks on every pull request.
