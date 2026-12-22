# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- `OutputType::Status`: an empty response with the code of the `status` parameter, for a `404` returned by `setup()`.
- `AbstractPipelineHandler::prepareErrorOutput()`: the `Output` answered when `process()` or `prepareOutputData()`
  throws; by default the exception is thrown again.

### Changed

- `Dialog\AbstractDialogInit` and `Dialog\AbstractDialogConfirm` answer with `Bleet\Enums\DialogResponseAction`, the
  name of the enum in `blackcube/bleet` (it was `DialogAction`).

## [1.1.0] - 2026-12-02

## [1.0.0] - 2026-10-25

Initial release.
