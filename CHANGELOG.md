# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

- [kc] kettle-jem/prepare: updated 26 project files since the last release:
  - configuration (1)
  - dependencies (23)
  - other (2)

- [kc] kettle-jem/template: updated 36 project files since the last release:
  - code and tests (1)
  - dependencies (8)
  - documentation (1)
  - other (7)
  - workflows (19)

### Deprecated

### Removed

### Fixed

### Security

## [0.1.7] - 2026-10-21

- TAG: [v0.1.7][0.1.7t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Changed

- [kc] kettle-jem/template: updated 14 project files:
  - code and tests (1)
  - dependencies (5)
  - other (2)
  - workflows (6)

- [kc] kettle-jem/prepare: updated 6 project files:
  - dependencies (6)

### Fixed

- license-eye workflow: make the `standard` gem license override versionless, so dependency bumps no longer break the license check with "standard | Unknown"

## [0.1.6] - 2026-10-20

- TAG: [v0.1.6][0.1.6t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Changed

- [kc] kettle-jem/prepare: updated 11 project files:
  - configuration (1)
  - dependencies (10)

- [kc] kettle-jem/template: updated 23 project files:
  - dependencies (2)
  - documentation (2)
  - other (1)
  - workflows (18)

## [0.1.5] - 2026-10-01

- TAG: [v0.1.5][0.1.5t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 14 project files:
  - dependencies (14)

- [kc] kettle-jem/template: updated 23 project files:
  - code and tests (1)
  - dependencies (2)
  - other (2)
  - workflows (18)

### Fixed

- Lint/LtsRuby/UnavailableMethod now reports instance APIs only when the receiver is an explicit matching constructor, avoiding guesses about untyped local receivers.

## [0.1.4] - 2026-09-08

- TAG: [v0.1.4][0.1.4t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Changed

- [kc] kettle-jem/prepare: updated 6 project files:
  - dependencies (6)

- [kc] kettle-jem/template: updated 4 project files:
  - dependencies (2)
  - other (2)

## [0.1.3] - 2026-09-07

- TAG: [v0.1.3][0.1.3t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Changed

- [kc] kettle-jem/prepare: updated 6 project files:
  - dependencies (6)

- [kc] kettle-jem/template: updated 5 project files:
  - dependencies (3)
  - other (2)

## [0.1.2] - 2026-09-07

- TAG: [v0.1.2][0.1.2t]
- COVERAGE: 97.47% -- 77/79 lines in 6 files
- BRANCH COVERAGE: 78.57% -- 11/14 branches in 6 files
- 44.44% documented

### Fixed

- Avoid false positives for ObjectSpace::WeakMap delete availability checks.

## [0.1.1] - 2026-09-07

- TAG: [v0.1.1][0.1.1t]
- COVERAGE: 98.68% -- 75/76 lines in 6 files
- BRANCH COVERAGE: 91.67% -- 11/12 branches in 6 files
- 44.44% documented

### Changed

- [kc] kettle-jem/prepare: updated 41 project files:
  - configuration (1)
  - dependencies (38)
  - other (2)

- [kc] kettle-jem/template: updated 22 project files:
  - configuration (1)
  - dependencies (9)
  - documentation (2)
  - other (9)
  - workflows (1)

### Fixed

- Document the plugin purpose in the README Synopsis section.

## [0.1.0] - 2026-08-09

- TAG: [v0.1.0][0.1.0t]
- COVERAGE: 98.68% -- 75/76 lines in 6 files
- BRANCH COVERAGE: 91.67% -- 11/12 branches in 6 files
- 44.44% documented

### Added

- Add a LintRoller plugin that gates catalogued Ruby core and standard library APIs by TargetRubyVersion.

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

- The Lint/LtsRuby/UnavailableMethod catalog now covers additional Ruby 2.5 through 3.3 core and standard library APIs, with constant-receiver matching for singleton APIs.

- The Lint/LtsRuby/UnavailableMethod catalog now covers Ruby 3.1 core APIs, including Array#intersect?, Class#subclasses, Enumerable compaction, MatchData methods, GC timing, Integer.try_convert, and thread APIs.

- Expand Lint/LtsRuby/UnavailableMethod with high-confidence Ruby 2.0 through 3.4 core and standard library APIs from the complete NEWS audit.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

- The LintRoller plugin now supplies only its API-gating rules; TargetRubyVersion remains owned by the consuming RuboCop configuration, and the catalog is audited against the full Ruby 2.0 through 3.4 NEWS.

### Fixed

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.
- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.
- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.

- Generated dep-heads workflows now include their checked-in appraisal Gemfile, and Ruby 3.1 stdlib appraisal references resolve to an existing modular Gemfile.

[Unreleased]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.6...v0.1.7
[0.1.7t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.7
[0.1.6]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.5...v0.1.6
[0.1.6t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.6
[0.1.5]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.4...v0.1.5
[0.1.5t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.5
[0.1.4]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.3...v0.1.4
[0.1.4t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.4
[0.1.3]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.2...v0.1.3
[0.1.3t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.3
[0.1.2]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.1...v0.1.2
[0.1.2t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.2
[0.1.1]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/v0.1.0...v0.1.1
[0.1.1t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.1
[0.1.0]: https://github.com/rubocop-lts/rubocop-lts-ruby/compare/968b2f62d3056d967753b1ee4fcdc3c958553b87...v0.1.0
[0.1.0t]: https://github.com/rubocop-lts/rubocop-lts-ruby/releases/tag/v0.1.0
