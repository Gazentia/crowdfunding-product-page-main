# Changelog

## Unreleased

### Build

- Replaced `node-sass` 4 with Dart Sass `1.77.8`.
- Pinned Webpack to `4.47.0` for Node 22 compatibility.
- Bundled the existing PNG favicon and removed `favicons-webpack-plugin` and its `sharp` dependency.
- Updated the npm lockfile and bumped Webpack's Terser plugin to `1.4.6` to fix JavaScript minification on Node 22.
