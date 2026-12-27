# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project follows Semantic
Versioning.

## [Unreleased]

## [0.9.1] - 2026-12-27

### Added
- AddressSanitizer + UndefinedBehaviorSanitizer CI job on every pull request
  and push (PR #6). The job builds Paddlefish v0.9.14 with sanitizers, links
  empdfer against the instrumented library and fails on any detected leak or
  sanitizer error.
- PDF output assertions in the sanitizer gate: conversion exit code, non-empty
  output file and `%PDF` header.

### Fixed
- Memory leaks in PNG loading: `empdfer::png_page` now frees row pointers,
  masks and pixel buffers (both the `png_malloc` and `malloc` paths used when
  separating the alpha channel) and destroys the libpng read structures
  (PR #7).
- Use-after-free in `empdfer::png_page`: buffer cleanup runs after
  `Page::add_image_bytes` and `create_jpeg` have consumed the pixel data
  (PR #7).

### Changed
- The snap build pins Paddlefish to the release tag `v0.9.14` instead of
  tracking a branch (PR #5).
- Snap smoke tests (Ubuntu, Debian and Fedora matrix) run only on `main` and
  release tags; pull requests are gated by the sanitizer job and the
  `build-snap` jobs (PR #5).
- Smoke jobs renamed to `smoke-snap-*` so every check reads as a snap test.
- CI version assertions derive the expected `--version` string from
  `CMakeLists.txt` instead of hardcoding it; future version bumps touch a
  single file (PR #8).
- Dropped the stale `core26` branch from the sanitizer push trigger.

## [0.9.0] - 2022-07-30

First version, when the version number first appeared in the build system.
No release tag was ever cut, so this section also aggregates later work
carried out while the version remained 0.9.0 (up to 2026-12-20).

### Added
- Command-line tool that embeds images into PDF documents using Paddlefish:
  JPEG input with colorspace detection and as-needed compression, multiple
  pages from multiple input files, configurable page size, PDF output to
  stdout or stderr, and a help message (2021).
- PNG input, both images without transparency and full alpha-channel
  handling (2022).
- Options to disable image shrinking and to rotate the image on the page
  (2022).
- CMake build with the `EMPDFER_USE_PNG` flag, `--version` output and
  rpath handling on Unix (2022).
- Snap package with strict confinement; base moved from core22 (2022) to
  core26 (PR #4).
- Snapcraft CI building amd64 and arm64 snaps (PR #3), plus smoke tests for
  the built snap on Ubuntu, Debian and Fedora (PR #4).
- FreeBSD build and compatibility with newer libjpeg versions (2022).

### Fixed
- Reading input files located outside the current folder (2022).

### Changed
- Strict ISO C++17 with the obsolete `-ansi` flag removed; the Makefile
  detects the architecture automatically (2026).
