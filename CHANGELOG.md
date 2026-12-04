# Changelog

All notable changes to LucidShark are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.1] - 2026-12-05

### Fixed
- **`mandatory: true` on a tool had no effect**: the loader filed the key under the tool's `options`, so `ToolConfig.mandatory` was always false and a mandatory tool could be skipped silently when `strict_mode: false`. It is now honoured
- **`lucidshark validate` rejected `fail_on.duplication: "5%"`**: scans already accepted a percentage, but the validator only allowed `above_threshold`, `any` and `none`
- **The scan guidance `init` writes was wrong for the CLI**: the skill, the `CLAUDE.md` section, the Cursor and Windsurf rules and the Claude Code hook gave `scan --fix --format ai` as the after-edit command. Without a domain flag that runs only the security domains, so nothing was linted or formatted. They now pass `--linting --type-checking --formatting`, map Dockerfiles to `iac` (the container domain only scans configured images), describe `domains=["all"]` as all domains on changed files rather than a full scan, give the duplication threshold scope default as `both`, and no longer break a multi-line example with a trailing comment after `\`
- **Autoconfigure guidance contradicted the plugins**: it said Go, C#, C++, Ruby, PHP and Swift had no built-in plugins, recommended flake8 (no plugin) and `coverage.extra_args` (not read since coverage stopped running tests), and its example configs used a top-level `ignore:` key, which is not valid and was dropped. It now names the native tools, suggests `testing.command` for skipping Java integration tests, and uses `exclude:`

- **clang-tidy, clang-format and cppcheck skipped `.c` files**: the three plugins shared by C and C++ filtered on the C++ extension list, which has `.h` but not `.c`. In a C project only headers were linted and formatted, and a changed `.c` file was dropped from cppcheck's targets
- **`apply_fix` reported success for issues it could not fix**: it always runs Ruff, so for an ESLint, Biome or other linter issue it changed nothing and still returned `success: true`. It now rejects non-Ruff issues and points to `scan(fix=true)`
- **`serve --watch` never ran a scan**: file events arrive on the watcher library's thread, where creating the debounce task failed. Events are now handed to the watcher's event loop, and each result is flushed so it reaches a pipe or file immediately
- **`--base-branch` hid real failures**: a failing test in a file the branch didn't touch, and any issue with no file path (container image findings, tools that failed to run), were filtered out, so `fail_on` never saw them. Test failures and issues without a file path are now always reported. Coverage and duplication are unchanged: they are still evaluated from their filtered percentages
- **A failing custom command did not fail the scan**: when a `command` for linting, type checking, formatting or coverage exited non-zero without parseable output, the generic issue was MEDIUM, which `fail_on: error` ignores. It is now HIGH, like a failing `testing.command`
- **`strict: true` stopped pyright from checking anything**: LucidShark passed `--level strict`, which pyright rejects (`--level` only takes `error` or `warning`), so pyright exited at once and the scan reported no type errors. The flag was also added when `strict: true` was set on mypy and pyright was configured too. Pyright has no command-line switch for strict mode, so the flag is gone; `strict: true` on pyright now logs a warning pointing to `typeCheckingMode` in pyright's own config
- **Biome 2 reported no lint issues, and its fixes failed**: Biome 2 changed the JSON reporter layout, so every diagnostic failed to parse and the linting domain passed; it also removed `biome check --apply`. The parser now reads both layouts and fixes use `--write` (Biome 1.8 and later). With Biome 1.x every issue was reported on line 1 and messages had doubled spaces; lines and columns now come from the diagnostic's span
- **A threshold of 0 was replaced by the default**: on the CLI, `coverage.threshold: 0` or `--coverage-threshold 0` was enforced as 80%, and `duplication.threshold: 0` as 10%. `--dry-run` also showed 10% instead of the configured duplication threshold
- **`init` deleted the other servers in an unparseable `.mcp.json`**: when the file was not valid JSON (a trailing comma is enough), `init` replaced it with one containing only LucidShark. It now leaves the file unchanged and exits with an error
- **`lucidshark scan` ignored `pipeline.security.exclude`**: only MCP scans applied it. The CLI now applies it to every security scanner as well
- **The CLI duplication threshold scope fell back to `changed`** when the config had no `duplication` section; the config loader and MCP default to `both`, and so does the CLI now
- **`QUALITY.md` listed Linting, Type Checking, Formatting and Testing twice**: `scan` added the tool domains to `executed_domains` twice. The list is now unique, and `overview` also drops duplicates found in scans cached by older versions
- **A downloaded update was applied even with `settings.auto_update: false`**: the check at startup did not read the setting, so an update staged before auto-update was switched off was still installed on the next run
- **`--fail-on` switched off the coverage and duplication checks**: with the flag set, `fail_on.coverage: below_threshold` and `fail_on.duplication: above_threshold` (or `N%`) were skipped, so a run could pass with coverage under its threshold. `--fail-on` now replaces only the severity rules; the percentage rules still apply
- **MCP scans ignored `threshold_scope` from `lucidshark.yml`**: coverage and duplication always used the built-in scope unless the tool argument was passed. The config value is now used
- **MCP and the CLI disagreed on duplication defaults**: without a `duplication` section MCP used a 5% threshold and 7 minimum lines, the CLI 10% and 4. MCP now uses 10% and 4 too
- **Kotlin projects were also detected as Java, and Java projects with `build.gradle.kts` as Kotlin**: `pom.xml` and `build.gradle(.kts)` no longer count as a sign of Java when the project has Kotlin sources and no `.java` files, and Gradle build scripts no longer count as Kotlin sources
- **Scala coverage could come from an old report**: `sbt test` does not write a Scoverage report, so the coverage domain read whatever an earlier run had left. With sbt-scoverage declared in `project/*.sbt`, tests now run as `sbt coverage test coverageReport`
- **`lucidshark validate` treated a `coverage` section without `enabled` as switched on** and warned that coverage needs testing; scans treat it as off
- **Biome documentation links led to missing pages**: `lint/suspicious/noDoubleEquals` was linked as `.../lint-suspicious-nodoubleequals`. Links now use the rule page (`.../no-double-equals`), and non-rule diagnostics get no link
- **`overview.enabled: false` was ignored**: `overview --update` still wrote `QUALITY.md` and the history file. It now writes nothing and says so
- **`overview.domains` had three different defaults**: an `overview` section without `domains` left out formatting and testing. All ten domains are now the default everywhere
- **Scala plugins were never filtered by project language**: scalafix, the Scala compiler, sbt and Scoverage were missing from the plugin language table, and Biome, Prettier and Duplo listed fewer languages there than the plugins support
- **MCP fix instructions used the generic `FIX_ISSUE` action for formatting and duplication issues**: they are now `FIX_FORMATTING` and `REDUCE_DUPLICATION`

### Changed
- **`lucidshark validate` warns about `coverage.extra_args` and `testing.exclude`**, which are accepted but have no effect
- **gosec, ktlint and detekt are handled like the other self-downloading tools**: the tool check before a scan no longer downloads them; they are fetched when they first run
- **Removed the unused `PackageInstaller` class** (`lucidshark.generation.package_installer`); no command ever called it
- **`serve --port`, `status --tools` and `status --config` are hidden from `--help`**: they never had an effect. They are still accepted, so existing scripts keep working
- **Help text matches behaviour**: `scan --base-branch` filters issues, coverage and duplication (not just coverage); `--config` lists all four file names searched; the MCP `scan`, `apply_fix` and `get_status` descriptions now state that `formatting` is a valid domain, that `apply_fix` is Ruff-only, that `get_status` reports only security domains, and that `linting_threshold_scope`/`type_checking_threshold_scope` currently have no effect over MCP
- **Documentation synced with the code** across `README.md`, `docs/help.md` (also served by `lucidshark help` and the MCP `get_help` tool), `docs/main.md`, `docs/incremental-scanning.md`, `docs/exclude-patterns.md` and `docs/languages/`. Among other things: pip/uvx installation and the CI examples that lost their install step when pip distribution was removed; which domains a flagless `scan` runs; the default output format; `--fail-on` scope; exit codes (4 is never returned); the MCP response shape; `check_file` domains; the `scanners:` section; which tools apply `exclude` patterns; `ignore_issues` duplicate handling; config file layering; and which tools LucidShark downloads
- **Distribution channels documented**: `README.md`, `docs/help.md` and `docs/main.md` now state that every release goes to GitHub Releases, PyPI and the official MCP Registry (`io.github.toniantunovi/lucidshark`), and that only the standalone binary self-updates. `docs/incremental-scanning.md` no longer says the MCP `scan` tool ignores `threshold_scope` from `lucidshark.yml`
- **Release pages carry complete installation instructions**: the GitHub release notes now cover the install script (latest and pinned), manual download with per-platform assets and checksum/attestation verification, pip and uvx pinned to the release, the MCP Registry, first steps after installing, and setup for Cursor, Windsurf and Aider. The MCP config example now passes `serve --mcp .`

## [0.10.0] - 2026-11-08

### Added
- **Multi-tool `init`**: `--cursor` (`.cursor/mcp.json` and an always-applied `.cursor/rules/lucidshark.mdc`), `--windsurf` (`.windsurf/rules/lucidshark.md` plus a printed snippet for Windsurf's global MCP config), `--aider` (`lint-cmd`/`auto-lint`/`read` in `.aider.conf.yml` and a `CONVENTIONS.md` section), `--claude-code` and `--all-tools`. With no tool flag, `init` still configures Claude Code only. `--dry-run`, `--force` and `--remove` work per tool and shared files are merged through managed sections (#157)
- **MCP Registry metadata**: `server.json` for `io.github.toniantunovi/lucidshark` and the PyPI ownership marker in `README.md` (#157)
- **PyPI distribution**: `pip install lucidshark` / `uvx lucidshark`. Each tagged release now publishes to PyPI via Trusted Publishing and then to the official MCP Registry (#157)

## [0.9.0] - 2026-11-07

### Removed
- **Telemetry**: the anonymous PostHog usage analytics (`scan_completed`, `init_completed`, `autoconfigure_initiated`) are gone, along with the `posthog` dependency and the `LUCIDSHARK_TELEMETRY` / `DO_NOT_TRACK` / `~/.lucidshark/telemetry-optout` opt-outs. LucidShark no longer sends any data. Existing `~/.lucidshark/anonymous-id` files are unused and can be deleted (#155)

## [0.8.6] - 2026-11-07

### Changed
- **Managed tools updated**: Trivy 0.74.0 to 0.76.2, OpenGrep 1.29.0 to 1.33.1, Checkov 3.3.16 to 3.3.20, gosec 2.29.0 to 2.30.0, PMD 7.27.0 to 7.29.0, Checkstyle 14.1.0 to 14.4.0, SpotBugs 4.10.4 to 4.10.5. ktlint, detekt and duplo were already at latest. SHA-256 pins regenerated (#153). Checkov is held at 3.3.20 because every release since 3.3.21 dropped the `linux_arm64` binary
- **Python dependencies refreshed**: 45 pins, resolved together on Python 3.10, including cryptography, certifi, idna, starlette, PyJWT and pydantic. `mcp` stays on 1.x
- **GitHub Actions**: checkout, setup-python, setup-node and codecov-action v6 to v7

## [0.8.5] - 2026-11-07

### Security
- **Every download is now integrity-checked**: previously the install script, the self-updater and all ten managed tool downloads (Trivy, OpenGrep, Checkov, gosec, PMD, Checkstyle, SpotBugs, ktlint, detekt, duplo) trusted whatever HTTPS returned. Now:
  - Tool downloads are verified against SHA-256 pins shipped inside LucidShark for each exact version, asset and platform (`bootstrap/checksums.py`, 24 pins). A mismatch is rejected before anything is written, and a URL without a pin is refused before any network access.
  - `scripts/update_tool_checksums.py` regenerates the pins. It captures the URLs from the plugins themselves and cross-checks each hash against the digest GitHub recorded at upload. A unit test fails when a tool version or asset name changes without re-pinning.
  - Releases publish `SHA256SUMS` and a signed build provenance attestation for every binary.
  - `install.sh` verifies the binary against `SHA256SUMS` before making it executable. `--insecure-skip-checksum` exists only for installing releases that predate the checksum file.
  - The self-updater only stages an update whose hash matches the release's `SHA256SUMS`, and skips releases without one. The hash is recorded with the staged binary and checked again before the update is applied.

### Fixed
- **`--format json` and `--format sarif` output was invalid whenever a `fail_on` policy failed**: since 0.8.3 the `Failed fail_on policy: ...` reason was printed to stdout after the report, so anything parsing the report (CI tooling, the integration test harness) got a JSON decode error and saw zero issues. The reason now goes to stderr.
- **Vulnerable dependency pins**: PyJWT 2.13.0 to 2.15.0 (CVE-2026-102268 and others), urllib3 2.7.0 to 2.8.0, mcp 1.29.1 to 1.30.0, certifi 2026.7.22 to 2026.10.18. These CVEs were published after 0.8.4 and failed the `security: high` gate on every CI run.

## [0.8.4] - 2026-09-16

### Fixed
- **scalafmt ran on every project, whatever the language**: `filter_plugins_by_language` reads the `PLUGIN_LANGUAGES` map rather than a plugin's own `languages` property, and treats a plugin absent from that map as having no language restriction. scalafmt was the only formatter missing from it, so a `--all` scan of a Java project selected a Scala formatter, found it was not installed, and failed the build as a mandatory tool skip — with every domain still reporting PASS, since a missing mandatory tool belongs to no domain and bypasses `fail_on`. scalafmt is now restricted to Scala, and a test asserts every discovered formatter is mapped so the next omission fails at test time rather than in a user's CI

## [0.8.3] - 2026-09-16

### Fixed
- **A failing `fail_on` policy was invisible outside `--debug`**: the reason a domain tripped its threshold was written only to a debug log, so at normal verbosity a scan could print `DUPLICATION: PASS` for every domain and still exit non-zero, leaving CI red with nothing in the output to explain it. The two notions of "pass" differ — a domain can be within its own metric threshold while its `fail_on` rule still fails the build on the underlying issues — and only one of them was reported. The reason is now printed

## [0.8.2] - 2026-09-15

### Fixed
- **`--base-branch` failed coverage when every changed file was excluded**: filtering coverage to the changed files produced an empty set, and an empty set was indistinguishable from a coverage run that collected nothing, so it reported 0.0% and failed the threshold while the tests passed. A project whose `coverage.exclude` patterns cover the changed paths failed every such PR. A filtered result now records that it narrowed a run that did have data, and an empty scope passes instead. A run that genuinely measured nothing still fails, unfiltered or filtered. An empty scope is also reported as "no measurable lines" rather than 0.0%, which previously read as a broken build sitting next to a passing test suite

## [0.8.1] - 2026-09-15

### Fixed
- **Custom `command`, `pre_command` and `post_command` failed in the frozen binary**: PyInstaller's bootloader prepends its extraction directory to `LD_LIBRARY_PATH` and child processes inherited it, so `/bin/sh` resolved the bundled `libreadline.so.8` instead of the system one and aborted before running anything (`symbol lookup error: undefined symbol: rl_trim_arg_from_keyseq` on distributions shipping a newer readline than the bundle). The reported exit code 127 looked like a genuine test failure. LucidShark now restores the pre-launch loader path for everything it spawns, which also covers the other bundled libraries whose SONAME shadows a system one (`libtinfo.so.6`, `libz.so.1`, `libgcc_s.so.1`, ...)

## [0.8.0] - 2026-09-04

### Changed
- **Updated managed security scanners and language tools**: Trivy 0.72.0 to 0.74.0, OpenGrep 1.25.0 to 1.29.0, Checkov 3.3.8 to 3.3.16, gosec 2.28.0 to 2.29.0, PMD 7.26.0 to 7.27.0, Checkstyle 13.8.0 to 14.1.0, SpotBugs 4.10.3 to 4.10.4. Checkstyle 14 is a major upgrade, so Java projects may see a different set of findings (#127)
- **Refreshed Python dependencies**: 36 packages bumped, resolved as a set against Python 3.10, including cryptography 49.0.0 to 50.0.1, certifi, idna and charset-normalizer, plus major upgrades to anthropic 1.x, openai 3.x and starlette 1.6. `mcp` is held at 1.29.1 because 2.x rewrote the low-level server API and needs an MCP server migration (#127)
- **Pinned ruff and pyinstaller**: both floated on `>=` in `requirements-dev.txt` and resolved to latest on every fresh CI install, so builds broke on days nothing changed. ruff is pinned to 0.15.22 and PyInstaller to 6.21.0 (#127)

### Fixed
- **ktlint was never downloadable**: the plugin requested a `ktlint-{version}.jar` release asset that upstream has never published, so every ktlint download returned 404, at the pinned version and at every version before it. It now fetches the correct `ktlint` asset, a self-executable fat JAR (#127)
- **gosec ignored the configured version pin**: a stale inline default of 2.21.4 sat behind `get_tool_version("gosec", default=...)`, a third version pin separate from `pyproject.toml` and the bootstrap fallbacks. gosec now resolves from the pin like every other plugin (#127)
- **Integration tests could not run**: `integration-tests.yml` installed the package and dev requirements but never `requirements.txt`, and since `pyproject.toml` declares no `[project].dependencies`, the runtime dependencies were simply absent. Three project integration tests also asserted on a coverage-only scan, which is now rejected because coverage requires testing to produce the files it reads (#127)

## [0.7.9] - 2026-07-19

### Changed
- **Telemetry simplified to 3 events** — `scan_completed`, `init_completed`, `autoconfigure_initiated`. Removed per-command tracking. `scan_completed` now includes the effective config and scan results from the same data source as reporters. See `lucidshark help` for full transparency documentation
- **Updated managed security scanners and language tools** — Trivy 0.69.3 to 0.72.0, OpenGrep 1.16.5 to 1.25.0, Checkov 3.2.513 to 3.3.8, gosec 2.25.0 to 2.28.0, PMD 7.23.0 to 7.26.0, Checkstyle 13.3.0 to 13.8.0, SpotBugs 4.9.8 to 4.10.3
- **Refreshed Python dependencies** — bumped runtime dependencies to latest, including security-relevant updates (cryptography, certifi, urllib3, requests, idna) and major upgrades (mypy 2.x, starlette 1.x, anthropic, openai, langchain stack), resolving all open Dependabot alerts on the root manifest

### Fixed
- **Security scanner telemetry tracking** — `DomainRunner.run_security()` now correctly tracks executed scanners, fixing missing tools in scan metadata
- **Coverage/duplication thresholds silently skipped under `--base-branch`** — `_check_domain_thresholds` iterated only over domains with surviving issues, but the changed-files filter strips the summary-only `UnifiedIssue` (`file_path=None`) emitted for coverage-below-threshold and duplication breaches. Threshold checks now iterate over every configured `fail_on` domain, so `coverage: below_threshold` and `duplication: above_threshold` correctly fail PR scans.

## [0.7.1] - 2026-04-04

### Added
- **Background auto-update for standalone binaries** — binary installations now check for updates automatically and self-update in the background
- **Anonymous opt-out telemetry** — usage analytics via PostHog to help prioritize development, with full opt-out support in settings
  - MCP tool invocations instrumented for telemetry

### Fixed
- **Extensive plugin bug fixes across all languages** — comprehensive quality pass after 0.7.0 language expansion
  - Python: 8 bugs fixed in plugin support
  - Go: 6 bugs fixed in plugin support
  - Java: multiple bugs in language support
  - Scala: 5 bugs in language support
  - Kotlin: duplicate files from overlapping directories, unhandled RuntimeError
  - PHP: double-counting, binary lookup order, dead code
  - Ruby: detection, doc URLs, SimpleCov, and init consistency
  - Swift: multiple bugs in language support
  - C#: regex, formatter stats, version detection, shared utils
  - C++: various support bugs and quality scan issues
  - Rust: severity mapping, error handling, and dead code
- Added missing `.mts`/`.cts`/`.mjs`/`.cjs` file extension support across JavaScript/TypeScript plugins
- Bumped vulnerable dependencies flagged by Trivy SCA

## [0.7.0] - 2026-03-29

### Added
- **Full Kotlin language support** — ktlint linter, detekt static analyzer, and duplication detection
- **Full C# language support** — linting, formatting, type checking, testing, and coverage via dotnet toolchain
- **Full C language support** — clang-tidy, clang-format, cppcheck, ctest, and gcov
- **Full C++ language support** — same toolchain as C with C++-specific configuration
- **Full Scala language support** — scalafmt, scalafix, sbt test, and coverage
- **Full Swift language support** — SwiftLint, swift-format, swift build, swift test, and coverage
- **Full Ruby language support** — RuboCop, RSpec, SimpleCov, and duplication detection
- **Full PHP language support** — PHP_CodeSniffer, PHPStan, PHPUnit, and coverage
- Comprehensive coverage configuration guidance added to help and autoconfigure documentation
- Documentation updated for all newly supported languages (Kotlin, PHP, C#, C/C++, Scala, Swift, Ruby)

### Changed
- Increased duplo `min_lines` default from 7 to 10
- Bumped tool versions: opengrep, checkov, gosec, pmd, ktlint, detekt, duplo
- Bumped codecov/codecov-action in GitHub Actions

### Fixed
- Use `defusedxml` for all XML parsing to prevent XXE vulnerabilities
- Build Linux binaries with glibc 2.31 for broader compatibility
- Bundle `help.md` directly in binary instead of symlink
- JaCoCo absolute paths during partial scans
- PyInstaller hidden imports for all new language plugins
- Various CI, type checking, and formatting fixes across new plugins

## [0.6.15] - 2026-03-23

### Improved
- **`ignore_issues` configuration documentation and error messages**  -  significantly improved user experience when configuring issue suppression
  - Added comprehensive "Finding rule IDs" section to help documentation explaining how to extract correct rule identifiers from scan output
  - Enhanced validation error messages with concrete examples showing both simple and structured formats
  - Intelligent unmatched entry warnings that detect when users mistakenly use internal LucidShark IDs (e.g., `trivy-38a779a616911baf`) instead of CVE/GHSA identifiers (e.g., `CVE-2026-29062`)
  - Clear distinction between security issues (use CVE/GHSA from title) and linting issues (use rule code in brackets)
  - Common mistake examples in documentation showing incorrect vs. correct usage

## [0.6.4] - 2026-03-15

### Added
- **gosec** Go-specific SAST scanner plugin  -  inspects Go AST for 30+ security rule categories (SQL injection, command injection, weak crypto, hardcoded credentials, file permissions, SSRF, etc.)
  - Managed binary: auto-downloaded from GitHub releases on first use (version 2.21.4), cached at `.lucidshark/bin/gosec/{version}/`
  - CWE-mapped findings with confidence ratings (HIGH/MEDIUM/LOW)
  - Supports `// nosec` annotations for suppressing known false positives
  - Runs alongside OpenGrep for defense-in-depth (both produce SAST findings with tool-prefixed issue IDs)
  - Requires Go toolchain; auto-skips for non-Go projects
- **Mocha test runner plugin** for JavaScript/TypeScript  -  Mocha-native JSON reporter parsing with automatic NYC coverage wrapping
  - Stack trace location extraction for precise error reporting
  - Automatic config file detection (`.mocharc.json`, `.mocharc.js`, etc.)
  - 71 unit tests ensuring robust implementation
- Enhanced E2E test suites with comprehensive testing philosophy and quality standards
  - Critical testing philosophy section emphasizing bug finding over validation
  - Non-negotiable testing rules with detailed completion checklists (~40-60 verification questions per language)
  - Language-specific warnings for previously failed tests
  - Test completion certificates with pass/fail verdicts

### Changed
- Updated tagline from "Unified code quality pipeline" to "Unified code quality and security scanner" across all codebase locations
  - README.md, pyproject.toml, CLI help text, Claude skill descriptions, and documentation
  - Better reflects LucidShark's comprehensive capabilities across both code quality and security domains
- Bumped GitHub Actions dependencies: upload-artifact from v4 to v7, download-artifact from v4 to v8

### Fixed
- Linux binary builds now use manylinux_2_28 containers to lower glibc dependency from ~2.39 to 2.28 for broader compatibility
- Release workflow fixed to use actions/setup-python with --enable-shared required by PyInstaller
- Enabled domains by default when pipeline config section is None
- Track tools_executed in ScanContext for accurate scanners_used metadata
- Fixed test_apply_fix_exception to mock subprocess.run instead of removed _run_linting method
- Coverage data file path resolution improved
- Ruff format summary lines now skipped in output parsing
- All new plugins (gosec, Mocha, PMD, Checkstyle, SpotBugs) included in lucidshark.spec for binary distribution

## [0.6.0] - 2026-03-14

### Added
- **Full Go language support**  -  Go is now a fully supported language with dedicated tools across all quality domains
  - **golangci-lint** linter plugin  -  meta-linter with 100+ linters (staticcheck, gosimple, govet, errcheck, etc.)
  - **go vet** type checking plugin  -  compiler diagnostics + vet analyzers with `-json` output
  - **go test** test runner plugin  -  built-in Go test runner with `-json` output parsing
  - **go cover** coverage plugin  -  coverprofile format parsing
  - **gofmt** formatting plugin  -  canonical Go formatter
  - Go previously had: language detection, security scanning (Trivy/OpenGrep), duplication detection (Duplo)
  - Requires Go 1.16+ for `go vet -json` output; golangci-lint installed separately

## [0.5.57] - 2026-03-11

### Added
- **Strict mode** (enabled by default)  -  all configured tools must run successfully for a scan to pass
  - `settings.strict_mode: true` (default)  -  tool skips (not installed, missing prerequisites, execution failed) create HIGH severity issues
  - Per-tool `mandatory: true/false` option for fine-grained control when strict mode is disabled
  - Skipped tools now tracked with `ToolSkipInfo` and `SkipReason` (tool_not_installed, no_applicable_files, missing_prerequisite, execution_failed)
- **Testing failures now block scans**  -  when tests fail, a HIGH severity issue is created with pass/fail/skip/error counts
- **Skipped tools section** in reporter output  -  summary and AI reporters now show which tools were skipped and why, with suggestions for fixing
- **Domain status for all configured domains**  -  scan reports now show status for ALL configured domains, not just the ones that were executed
  - Domains that weren't executed show "Skipped" status (e.g., when running `--linting` only, other configured domains show as skipped)
  - New `enabled_domains` and `executed_domains` fields in `ScanMetadata` for tracking configuration vs execution
  - `get_all_configured_domains()` method added to `LucidSharkConfig` to list all domains configured in pipeline and scanners

### Changed
- **Breaking:** Coverage with 0/0 lines measured now fails instead of passing  -  previously returned 100% (vacuous pass), now returns 0% and fails any threshold
  - Added `has_data` property to `CoverageResult` for semantic clarity
  - `CoverageResult.passed` returns `False` when no coverage data is measured

### Fixed
- Missing bundled data files in PyInstaller binary distribution (pmd-ruleset.xml, checkstyle-google.xml, spotbugs-exclude.xml)

## [0.5.54] - 2026-03-10

### Added
- **SpotBugs type checker plugin** is now a managed tool  -  auto-downloaded from GitHub releases on first use, cached at `.lucidshark/bin/spotbugs/{version}/`
  - Managed binary: auto-downloaded on first use (version 4.9.8), no manual installation required
  - Requires Java runtime (any Java project already has one)
  - Analyzes compiled Java bytecode for bugs like null pointer dereferences, resource leaks, and concurrency issues
  - Bug categories: BAD_PRACTICE, CORRECTNESS, MT_CORRECTNESS, PERFORMANCE, SECURITY, STYLE, MALICIOUS_CODE
- **Checkstyle linter plugin** is now a managed tool  -  auto-downloaded from GitHub releases on first use, cached at `.lucidshark/bin/checkstyle/{version}/`
  - Default configuration: bundled Google Java Style (`checkstyle-google.xml`) with relaxed Javadoc rules
  - Custom config detection: `checkstyle.xml`, `.checkstyle.xml`, `config/checkstyle/checkstyle.xml`
  - Only requires Java runtime (any Java project already has one)
- **PMD linter plugin** for Java static analysis  -  complements Checkstyle with bug detection, design issues, performance, and complexity checks (296 rules across 8 categories)
  - Managed binary: auto-downloaded on first use from GitHub releases, cached at `.lucidshark/bin/pmd/{version}/`
  - Default ruleset: `rulesets/java/quickstart.xml` (118 rules); auto-detects custom configs (`pmd-ruleset.xml`, `pmd.xml`, `config/pmd/pmd.xml`, etc.)
  - JSON output parsing with PMD priority-to-severity mapping (1=Critical, 2=High, 3=Medium, 4=Low, 5=Info)
  - Uses `--file-list` for precise file targeting (respects gitignore patterns)
  - Requires Java runtime (any Java project already has one)
- PMD tool detection for existing project configurations
- `paths` option for `ignore_issues`  -  scope ignored issues to specific file paths with glob patterns

### Fixed
- Missing hiddenimports for PyInstaller binary distribution (PMD, Checkstyle, SpotBugs plugins)
- Cross-platform binary detection and replacement for stale binaries
- Flaky Checkstyle test on Linux CI

## [0.5.50] - 2026-03-08

### Added
- Vitest test runner plugin for JavaScript/TypeScript projects
- Vitest coverage plugin with Istanbul-compatible JSON report parsing (supports both `coverage-summary.json` and `coverage-final.json`)

### Changed
- **Breaking:** Removed `with_coverage` parameter from `run_tests()`  -  test runners that support coverage (pytest, jest, vitest, maven) now always include coverage instrumentation
- **Breaking:** Coverage plugins no longer run tests  -  removed `run_tests` parameter from `measure_coverage()`
- Coverage plugins return a `no_coverage_data` error issue when no existing coverage files are found, directing users to enable the testing domain
- Clean separation of concerns: testing domain produces coverage files, coverage domain only reads them

## [0.5.48] - 2025-03-07

### Added
- Incremental scanning improvements with better documentation
- `threshold_scope` configuration for linting, type checking, coverage, and duplication domains
- Support for applying thresholds to changed files only, full project, or both

### Fixed
- Threshold scope validation and loading in configuration
- Configuration examples across documentation
- Separated ignored issues from active issues in AI formatter output
- SpotBugs detection for all installation methods

## [0.5.46] - 2025-03-05

### Added
- `ignore_issues` configuration to acknowledge known issues without failing scans
- Strict tool validation before scans to catch misconfiguration early
- Pre-command support for coverage and other domains

### Fixed
- Missing plugins in PyInstaller spec for standalone binaries
- Ignored issues now clearly shown in all reporter outputs
- `init --force` preserves non-LucidShark hooks in VS Code settings.json

### Changed
- Init command now uses directive-first approach with MCP tools and PostToolUse hooks
- Duplo baseline tracking is now opt-in (default: false)
- Bumped Trivy to v0.69.2

## [0.5.41] - 2025-02-28

### Added
- MCP is now a required dependency (previously optional)
- AI-optimized output format (`--format ai`) for better Claude Code integration

### Changed
- Deduplicated AIReporter by delegating to InstructionFormatter
- Extracted shared AI formatting constants to reduce code duplication

## [0.5.40] - 2025-02-26

### Added
- `pre_command` support for all pipeline domains
- `command` and `post_command` unified across all domains
- Coverage domain now requires testing domain to be enabled

### Fixed
- Cargo test availability check improved
- Documentation synced with code behavior
- Always install to project root (removed global install option)

### Changed
- Bumped Duplo to v0.1.6

## [0.5.38] - 2025-02-24

### Added
- `test_command` and `post_test_command` options for custom test execution

### Fixed
- Global exclusion patterns now applied in Duplo git mode
- Duplication exclude patterns respected in git mode

### Changed
- Reduced code duplication in domain_runner and git modules

## [0.5.35] - 2025-02-22

### Added
- Git mode for Duplo with baseline tracking and caching
- Comprehensive common exclusions in autoconfigure output

### Fixed
- `help.md` bundled as package data so MCP `get_help` works in binaries
- CLAUDE.md now written to `.claude/CLAUDE.md` instead of project root
- Autoconfigure duplication defaults changed to 5% threshold, 7 min lines

## [0.5.31] - 2025-02-20

### Fixed
- GitHub URLs updated from lucidshark-code to toniantunovi

## [0.5.30] - 2025-02-18

### Added
- Full Rust language support (Clippy, cargo check, cargo test, Tarpaulin)
- Per-language reference documentation for all 15 supported languages
- Per-domain exclude patterns for all pipeline domains

### Removed
- Cursor IDE support (now exclusively focused on Claude Code)
- Presets system and CLI autoconfigure command (simplified configuration)

## [0.5.29] - 2025-02-15

### Added
- Devcontainer configuration for GitHub Codespaces
- SARIF reporter for GitHub Advanced Security integration
- Checkov scanner for Infrastructure-as-Code security scanning
- OpenGrep scanner for SAST (SemGrep-compatible rules)

### Fixed
- CI pipeline failures across Linux, macOS, and Windows
- Pyright type checking errors
- Security scan findings resolved

## [0.5.0] - 2025-02-01

### Added
- Plugin-based architecture with on-demand binary downloads
- Trivy scanner with SCA and container scanning
- Reporter plugin system (JSON, Table, AI, SARIF, Summary)
- Plugin discovery system

### Changed
- Major refactor to plugin-based architecture
- Switched to real PyPI for publishing

## [0.1.0] - 2025-01-15

### Added
- Initial release
- Core scanning pipeline with linting and type checking
- Python support (Ruff, mypy, Pyright)
- JavaScript/TypeScript support (ESLint, Biome, TypeScript)
- CLI with scan, init, validate, status, and doctor commands
- YAML configuration system
- CI/CD integration support

[0.7.1]: https://github.com/toniantunovi/lucidshark/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/toniantunovi/lucidshark/compare/v0.6.15...v0.7.0
[0.6.15]: https://github.com/toniantunovi/lucidshark/compare/v0.6.4...v0.6.15
[0.6.4]: https://github.com/toniantunovi/lucidshark/compare/v0.6.0...v0.6.4
[0.5.57]: https://github.com/toniantunovi/lucidshark/compare/v0.5.54...v0.5.57
[0.5.54]: https://github.com/toniantunovi/lucidshark/compare/v0.5.50...v0.5.54
[0.5.50]: https://github.com/toniantunovi/lucidshark/compare/v0.5.48...v0.5.50
[0.5.48]: https://github.com/toniantunovi/lucidshark/compare/v0.5.46...v0.5.48
[0.5.46]: https://github.com/toniantunovi/lucidshark/compare/v0.5.41...v0.5.46
[0.5.41]: https://github.com/toniantunovi/lucidshark/compare/v0.5.40...v0.5.41
[0.5.40]: https://github.com/toniantunovi/lucidshark/compare/v0.5.38...v0.5.40
[0.5.38]: https://github.com/toniantunovi/lucidshark/compare/v0.5.35...v0.5.38
[0.5.35]: https://github.com/toniantunovi/lucidshark/compare/v0.5.31...v0.5.35
[0.5.31]: https://github.com/toniantunovi/lucidshark/compare/v0.5.30...v0.5.31
[0.5.30]: https://github.com/toniantunovi/lucidshark/compare/v0.5.29...v0.5.30
[0.5.29]: https://github.com/toniantunovi/lucidshark/compare/v0.5.0...v0.5.29
[0.5.0]: https://github.com/toniantunovi/lucidshark/compare/v0.1.0...v0.5.0
[0.1.0]: https://github.com/toniantunovi/lucidshark/releases/tag/v0.1.0
