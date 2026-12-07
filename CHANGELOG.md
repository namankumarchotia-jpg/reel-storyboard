# Changelog — reel-storyboard

All notable changes to this project are documented here. Dates are in
UTC as recorded in the commit history on `main`.

## [0.1.0] — 2026-12-07

First release.

### Added

- Storyboard rules for short-form video: voiceover and on-screen text
  are treated as two separate scripts. `build`, `check_storyboard`,
  `overlap_ratio`, `pause_map`, and `voiceover_words`.
- Rules checked: voiceover is never the caption (overlap ratio must
  stay below 0.60); at least 3 pauses of 0.4s or more as real silence
  gaps; one on-screen text layer of 1–4 words per cut; numbers written
  as words, never digits, in the voiceover; footage must match the
  words or use a plain dark background.
- The storyboard check now reports sections missing a voiceover
  (`section N has no voiceover`) (pull request #9, by @PandaHUN777).
- CLI `reel-storyboard` with a `--check` mode for a storyboard file.
- Example files `examples/storyboard.json` and `examples/idea.json`.
- Tests: `tests/test_storyboard.py`.
- GitHub Actions CI workflow running the tests.
- Documentation: README, CONTRIBUTING, CODE_OF_CONDUCT,
  GOOD_FIRST_ISSUES, bug-report and feature-request issue templates,
  MIT LICENSE.
