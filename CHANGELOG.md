# Changelog

All notable changes to `empire-pack-python-situational-awareness` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [1.0.1]

### Fixed

- `vm_detection` and `system_language` called `run_command`, which neither module defined, so each shell check failed with a NameError; both now define it ([BC-SECURITY/Empire-Sponsors#1823](https://github.com/BC-SECURITY/Empire-Sponsors/issues/1823)).

## [1.0.0]

### Added

- Initial release: the `python-situational-awareness` modules, split from Empire core.
