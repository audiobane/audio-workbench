# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

The history of the tools before they were merged is in
[docs/changelog](docs/changelog).

## [Unreleased]

### Changed
- Updated repository URLs for the move to `audiobane/audio-workbench`.

### Fixed
- `bpm-lock --smooth` and `beat-split export --smooth` reject negative values
  and values from 1 to 4 instead of accepting them. Negative windows and
  windows of 1 to 3 beats silently behaved like `0` (a quadratic fits 3 beats
  exactly), and 4 was quietly widened to 5.
  The window is now `0` or at least `5`.

## [0.1.1] - 2026-12-08

### Changed
- Updated repository URLs, license attribution, and package author metadata
  for the move to `arnehendriksen/audio-workbench`.

## [0.1.0] - 2026-11-28

### Added
- `awb` (long form `audio-workbench`): one executable with the commands
  `bpm-lock`, `beat-split`, `stem-split` and `drum-kit`, merged from their
  repositories with full history. Commands are found through the
  `audio_workbench.commands` entry-point group.
- `separation` extra for `stem-split` and `drum-kit`, so `bpm-lock` and
  `beat-split` install without PyTorch.

### Changed
- Audio I/O, beat tracking and source separation moved to
  `audio_workbench.core`; beat-split no longer depends on bpm-lock, nor drum-kit
  on stem-split.
- Model weights are cached in `~/.cache/audio-workbench/audio-separator`; an
  existing `~/.cache/stem-split/audio-separator` is reused.
- `drum-kit` reports a missing model package as an error message instead of a
  traceback.
- The model tests run with `AUDIO_WORKBENCH_MODEL_TESTS=1`.

### Kept
- The former executables `bpm-lock`, `beat-split`, `stem-split` and `drum-kit`,
  as short forms of `awb <command>`.
- The tools' release tags, prefixed with the tool name (`bpm-lock-v1.2.2`).
