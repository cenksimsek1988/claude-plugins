# Changelog

All notable changes to the `cenk` catalog. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Every change gets an entry here and a new `version` in `.claude-plugin/marketplace.json`. Plugin versions are not kept here: each plugin has its own in its `plugin.json`.

## [0.4.0] - 2026-12-29

### Changed

- cenk-base comes from its branch `stable` (`ref`), which its workflow moves only when the tests of cenk-jobs and
  cenk-overtime pass with it: a change there that breaks one of them reaches nobody.
- README: updating a plugin does not update cenk-base; how to turn on auto-update.

## [0.3.0] - 2026-11-15

### Added

- cenk-base, from `cenksimsek1988/cenk-base` (plugin at the top of the repository): the shared profile of the cenk
  plugins, which cenk-jobs and cenk-overtime declare as their parent, so installing either from this catalog installs
  it too.

### Changed

- cenk-jobs' description: since its 0.35.0 a new setup asks before each application and free-text answer; applying on
  its own is a choice at setup.

## [0.2.1] - 2026-11-07

### Changed

- cenk-jobs' description: it applies on its own whenever the person's records answer every question (its
  0.15.0), no longer "after your go-ahead".

## [0.2.0] - 2026-11-06

### Added

- cenk-jobs, from `cenksimsek1988/cenk-jobs`, folder `plugins/cenk-jobs`, on the day that repository went public.

## [0.1.0] - 2026-11-06

### Added

- The catalog `cenk` (Cenk's design, 6 Nov 2026): one place for Cenk Simsek's public plugins, each fetched from its own GitHub repository over HTTPS.
- cenk-overtime, from `cenksimsek1988/cenk-overtime`, folder `cenk-overtime`.
