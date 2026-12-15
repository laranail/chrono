# Changelog

All notable changes to `laranail/chrono` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **The tz database moves from 2026.5 to 2026.6.** The catalogue is unchanged: regenerating under
  tzdata 2026.6 reproduces every identifier, abbreviation and alias, and only the recorded release
  (`resources/tzdata-version.txt`) and the generated files' version stamps move. The `php:8.5` image now
  bundles 2026.6, so the container's pin check refused the old 2026.5 pin.

- **The development container runs PHP 8.6.** Three things had to move with it. The test stack is
  Pest 5 and PHPUnit 13, because every paratest release that accepts PHP 8.6 requires PHPUnit 13.4;
  Pest 5 still supports PHP 8.4 and up, so the package's own `^8.5` floor is unchanged. `timezonedb`
  is built from its PECL release tarball with `phpize`, because the 8.6 images no longer bundle PEAR
  and have no `pecl` command. And `mbstring` is built into the image, because the 8.6 images no
  longer compile it in, and without it Pint refused to start and the generators produced different
  data. The suite records the same per-test assertions under Pest 5 as under Pest 4.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.11] - 2026-10-20

### Changed

- A guard now keeps literal credentials out of the tests, and every credential generated with
  `TestCredentials` named with a single word, so secret scanning has nothing to report.
  `laranail/package-tools` is raised to `^0.1.10`, which ships the purpose check.

## [0.1.10] - 2026-10-12

### Changed

- **The bundled IANA time zone database is 2026.5** (from 2026.4). The generated timezone enums, the alias map and `resources/tzdata-version.txt` are regenerated from it.

## [0.1.9] - 2026-10-05

### Added

- **Views and translations also answer to `laranail/chrono::`**, the composer package name, over
  the same files as `laranail-chrono::`, which stays for Blade tags and existing callers. This comes
  from `laranail/package-tools` `v0.1.3`, whose `hasViews()` / `hasTranslations()` register both
  forms, so the constraint is now `^0.1.3`. Guarded by `NamingConventionTest`, which reads the live
  view and translation registries.

### Changed

- **The weekly tz database bump opens its pull request as the Refresh Bot GitHub App.** A pull request
  opened with the workflow's own `GITHUB_TOKEN` starts no CI, so `main`'s required checks never reported
  on it. The workflow's own token now only reads the repository and files the fallback issue.

## [0.1.8] - 2026-09-28

### Changed

- **The tz database moves from 2026.3 to 2026.4.** The catalogue is unchanged: regenerating under PECL timezonedb
  2026.4 reproduces every generated file, and only the recorded release (`resources/tzdata-version.txt`) moves.
- **The bare command aliases are gone.** `chrono:doctor`, `chrono:list`, `chrono:show` and `chrono:sync` no longer
  resolve; use `laranail::chrono.doctor`, `laranail::chrono.list`, `laranail::chrono.show` and
  `laranail::chrono.sync`. A bare alias hands back the flat-registry collision the vendor-scoped name exists to
  prevent. Scripts calling the short names need updating.

### Fixed

- **The Docker `sync-check` reported every generated file as stale tzdata.** The job ran without installing
  dependencies, and the generators format through Pint before comparing, falling back to raw text without it. The
  job now installs dependencies, and `tools/sync-check.php` exits with "Pint is not installed" instead of a
  misleading staleness report. It blocked every change touching `docker/`, `docker.yml` or the tzdata pin.

## [0.1.7] - 2026-08-15

### Fixed

- The `Timezones` facade's `@method` block had drifted by twelve methods — every reconfiguration verb
  the service grew, including the eight `docs/tools/facade.md` demonstrates. The calls worked at
  runtime and were invisible to static analysis and IDE completion, so the docs promised something
  the type surface denied.
- A reflection test now asserts each facade matches the service behind it in both directions, so
  adding a public method fails until the facade catches up. Verified by deleting a `@method` line and
  watching it fail.

- **`SelectOptions` was never bound, so `PresentsTimezones` ignored `select.shape`.**
  `ServiceResolver` returns null for anything the container does not hold and every trait then
  constructs a default — right outside a framework, a trap inside one. `zoneOptions()` documented
  itself as returning "the configured picker shape" and returned the default one. The Blade component
  was unaffected because it reads the config directly, which is why nothing noticed.
- A test now asserts that **every** service the traits look up is bound, so the next unbound one
  fails immediately rather than degrading quietly. Verified by removing the binding and watching it
  fail.

- **`tz_offset()` ignored `display.offset_format`.** It took `Offset::format()`'s own default, so the
  same zone rendered `+03:00` through the helper and `UTC +03:00` through the picker, the API payload
  and every converted time in the same application, with no setting that explained the difference. It
  now reads the configured shape, and takes an optional third argument to override it for one call.
- The three global helpers had no test of any kind despite being documented as supported surface.
  They have one now; it is what found the bug above.
- `README.md` and `docs/release.md` both promised "a single moving `v0.1.0` tag", which eight
  immutable releases had already contradicted. A moving tag means two machines resolving `^0.1` on
  the same day can get different code — a strange property for a package whose argument is that
  reproducibility matters. The docs now describe what the package actually does, and why.
- `config/chrono.php` pointed at `laranail-chrono::messages.placeholder` for the picker's placeholder; the
  code reads `laranail-chrono::messages.select.placeholder`, so anyone following the comment would have
  translated a key nothing looks up.
- `docs/architecture.md` opened with "Two layers" and then documented a third; `docs/installation.md`
  showed a tzdata release the package has moved off.
- The dev-container workflow rebuilt the image from scratch instead of sharing the layer cache every
  other workflow uses, and could drift onto a different base or a stale action pin.

- CI's container jobs could not resolve dependencies. Two causes, both from moving into the
  container: the image runs as root against a checkout owned by the runner, which git refuses
  outright as "dubious ownership" — and because Composer shells out to git, that surfaced as a
  resolution error naming neither ownership nor git. The image now trusts mounted trees, which is the
  only kind it will ever see. Second, Composer resolved against GitHub anonymously and met the shared
  rate limit; every workflow now passes `COMPOSER_AUTH`, and `docker/run` forwards it.

### Changed

- **Every CI job now runs in the development container.** The compatibility leg on the runner's own
  PHP is gone, so nothing in CI installs PHP: tests, static analysis, the weekly drift check, the
  audit, the release and the tz bump all share one image with one PHP build, one ICU and one tz
  release — the same one `make docker-test` builds.
- The trade is deliberate and worth naming: CI no longer exercises Debian's PHP, glibc, or any ICU
  but the image's. A regression that only appears off-Alpine would now reach a release rather than a
  pull request. What it buys is that a green tick and a green local run mean the same thing.
- The dependency matrix survived the move — `prefer-lowest` was never about the host, it is Composer
  resolution, and it is what catches a constraint looser than the code.
- The image build is a local composite action rather than five copies of the same steps, and CI runs
  commands through `docker/run` so its steps read as the commands they are.
- The tz bump writes the candidate release to the version file *before* rebuilding, so the image's own
  build-time check is what refuses to generate against the wrong database. One guard fewer to keep
  honest.

## [0.1.6] - 2026-08-11

### Changed

- **CI runs the suite and static analysis inside the development container**, so a contributor's
  `make docker-test` and the canonical CI job agree on the PHP build, the extensions, the tz release
  and the ICU version. ICU is the one that prompted this: every localised zone name and human date
  format comes from it and its output moves between major versions, so passing on ICU 78 locally
  while CI ran ICU 74 meant two suites wearing one name.
- `sync-check` in CI no longer needs an extension pin threaded through the workflow — the image
  carries the pinned release by construction, so the gate cannot skip while still reporting green.
- A second `host` job keeps running on the runner's own PHP as a compatibility check. This package
  exists because hosts disagree about time; proving it on exactly one host would be an odd way to
  make that argument, and a disagreement between the two legs is information worth having.

## [0.1.5] - 2026-08-11

### Fixed

- **An unreachable cache took `Timezones` down with it.** `CachedTimezoneRepository` let a store
  failure propagate, so a `cache` table nobody had migrated, a Redis that was down, or a driver
  misconfigured in one environment turned `Timezones::of()` into a `QueryException`. A cache is an
  optimisation, and one that can fail a request is not one; reads, writes and flushes now fall
  through to the tz database, which is always correct and only slower. Found by running the suite in
  the development container, where the default store had no table behind it.

### Added

- A `Makefile` as the single entry point — `make` lists host targets and container targets
  separately, with the pinned tz release named in the heading.
- A development container — `docker/Dockerfile` and `compose.yaml` — carrying the tz release this
  repository was generated against, so `composer sync-check` and the generated-data tests are real
  without installing anything on the host:

  ```bash
  docker compose run --rm chrono composer test
  ```

  It reads the pinned release from `resources/tzdata-version.txt` at build time rather than
  restating it, and **fails to build** if the extension does not then report that release. An image
  quietly carrying the wrong database would make every check inside it skip, which looks identical to
  passing.

  It is a development environment, not an artifact: nothing is published to a registry, and using
  `laranail/chrono` never requires it. A `docker.yml` workflow builds it when the image or the pin
  moves, so a tool nobody runs daily cannot rot unnoticed.

  Built on Alpine — 253MB against the 906MB a Debian image cost — with `icu-data-full`, without
  which `intl` loads, every call succeeds, and every locale silently renders in English.

## [0.1.4] - 2026-08-11

### Added

- A weekly `tzdata-bump.yml` and `tools/tzdata-release.php`. The workflow regenerates against the
  newest PECL release, runs the suite, `sync-check` and `lint` against it, and opens a pull request
  saying whether any identifier, abbreviation or alias actually changed or whether the release only
  altered transition rules. The proof happens in the bump job because a pull request raised by a
  workflow does not trigger CI itself, and an unverified proposal would be worse than none. Where an
  organisation forbids workflow tokens from opening pull requests, it pushes the verified branch and
  files an issue with the link rather than throwing the work away.

- The tz database moved from **2026.1 to 2026.3**. Nothing in the generated catalogue changed —
  419 canonical identifiers, 179 legacy, 144 abbreviations and 128 curated aliases either side, with
  only the version stamps differing. That release altered transition rules, not the set of zones.

### Changed

- When `composer sync-check` skips, it now prints the two commands that would make it run here —
  `pecl install timezonedb-<pinned>` and the `.ini` line — with the pinned release substituted in. A
  skip that explains itself and stops is a message people learn to scroll past.
- The tz database pin is single-sourced. The workflows read `resources/tzdata-version.txt` at run
  time instead of restating the release, so regenerating *is* pinning and the two cannot drift.
  Previously the version appeared in three workflow files, which made a bump a change to
  `.github/workflows/*` — something the default `GITHUB_TOKEN` may not push, so the automation could
  do everything except the last step. Two things that must agree are worse than one thing.

## [0.1.3] - 2026-08-11

### Changed

- **`composer sync-check` is a real check in CI again.** The release the generated files were built
  against is now committed in `resources/tzdata-version.txt`, written by the generators themselves,
  and the workflows pin the PECL `timezonedb` to it. Previously the gate skipped on every CI run,
  because Ubuntu's PHP reports `0.system` and there was nothing to compare against.
- It now distinguishes two failures that look alike: *the data is stale* (the generators produce
  something else on the right database) and *the host cannot tell* (the database is not the one the
  files describe). The second is fatal in CI, where it means the pin has broken and the gate has
  silently stopped running, and merely reported on a laptop whose PHP bundles a different release.
- The weekly drift job asserts the pin loaded, rather than only that some version exists. A detector
  that cannot measure should stop rather than report.

## [0.1.2] - 2026-08-11

### Fixed

- **A system-tzdata build put files in the timezone catalogue.** Built `--with-system-tzdata` — which
  is how the official Docker images, Debian and Ubuntu all ship PHP — `listIdentifiers()` reports
  whatever is in `/usr/share/zoneinfo`, including `tzdata.zi` and `leapseconds`. They reached a
  picker as if they were places, and `new DateTimeZone('leapseconds')` throws, so a catalogue built
  from the raw list was one `->of()` away from a fatal error on the most common production image
  there is. Entries that name a file are filtered out.
- **Every zone read as placeless on those same builds.** `Location` detected an absent location by
  the bundled database's `??`/-90/-180 sentinel; a system build writes `0.0/0.0` with a `?` comment
  instead, so rule-less zones came back as a location in the Gulf of Guinea. A zone with no country
  is not a place, which is the only test that holds across builds.
- `laranail::chrono.doctor` warned that tzdata was stale on every well-maintained Debian host, because
  `timezone_version_get()` returns the literal `0.system` there and no comparison against it can
  succeed. It now reports where the data comes from and says the OS package is what keeps it current.
- `tools/generate-alias-map.php` died rather than stepping over a non-zone entry.

### Added

- `TimezoneRepository::usesSystemDatabase()`, surfaced as `Timezones::usesSystemDatabase()`.

### Changed

- `composer sync-check` and the generated-data tests skip on a host whose tz database carries no
  release, instead of failing. Comparing files generated elsewhere byte for byte is not a check when
  there is no version to compare against — it is a red build no commit caused. Drift is still caught
  weekly by `tzdata.yml`.
- The generated-enum parity test compares against the list the package exposes rather than PHP's raw
  one, so it asserts what consumers actually get.
- GitHub Actions re-pinned: `actions/checkout` v7.0.1, `softprops/action-gh-release` v3.0.2 and
  `actions/github-script` v9.0.0, each to the commit its tag points at.

## [0.1.1] - 2026-08-11

### Added

- **Traits.** Eight of them, so a class can have the package's behaviour in one `use` line and keep
  it outside a framework. `InteractsWithClock`, `InteractsWithTimezones`, `ResolvesLocalTimes`,
  `ConvertsTimezones`, `PresentsTimezones` and `RendersDateTimes` in `Core\Concerns`, composed by
  `InteractsWithChrono`; `HasTimezone` for an Eloquent model; `FreezesChronoTime` for a test case.
  Inside an application they return the *configured* services, so a helper using one cannot quietly
  opt out of the daylight-saving policy and catalogue everything else obeys; outside one they
  construct working defaults with no wiring.
- `Core\Support\ServiceResolver`, the seam that makes both of those true at once — a closure the
  provider installs at boot, and nothing in `Core` that knows what a container is.
- `TimeConverter::to()` now accepts anything the resolver does, matching `Timezones::of()`.
- `select.shape` on the presenter and the Blade component: one setting carries a picker's grouping
  and label template together, and `<x-laranail-chrono::timezone-select shape="flat" />` overrides it for one
  field. `TimezonePresenter::shape()` and `toShape()` expose the same four shapes to code.
- `DstPolicy`, `DisplayOptions` and `SelectOptions` — the configured daylight-saving pair, offset
  shape and picker defaults as value objects, bound in the container and reachable through
  `Chrono::display()`.
- `Timezones::onGap()`, `onAmbiguity()`, `withDst()` and `preservingAliases()`, and
  `Timezone::withDst()`, for narrowing those choices to one service or one zone.
- Every entry point now accepts a string-backed enum case or any `Stringable` — `Timezones::of(
  Timezone::AmericaNewYork)` — by unwrapping it to the string it spells and judging that string like
  any other. An abbreviation enum still has to earn its answer from the abbreviation strategy.
- `laranail::chrono.doctor` reports the daylight-saving pair in force and the size of the configured catalogue,
  and fails outright when that catalogue matches no zones.
- `TimezoneRepository::isCanonical()`.

### Fixed

- **`DateFormatter` threw on the most ordinary input there is.** ICU rejects the zone names PHP
  produces for an ISO 8601 string — `Z` for a UTC suffix, `+03:00` for an offset — so formatting an
  instant parsed from a JSON payload, an API response or a round-tripped `format('c')` was an
  `IntlException` rather than a rendering. Those zones now render as a fixed `GMT±HH:MM`.
- **Nine configuration keys were documented and never read**: `dst.on_gap`, `dst.on_ambiguous`,
  `display.offset_format`, `display.datetime_format`, `select.shape`, `select.placeholder`,
  `doctor.strict`, `resolution.canonicalise` and `catalogue.sort`. Setting `dst.on_gap = throw` did
  nothing at all — the one setting the package exists for. All are wired, and `ConfigWiringTest` now
  walks the whole config file and fails on any key the source never mentions.
- A deprecated identifier reported no country, no flag and no coordinates, because PHP gives an alias
  the `??`/-90/-180 sentinel rather than a place. `Timezone::location()` follows the alias, so a
  picker offering legacy spellings no longer shows half its rows as placeless.
- `Chrono::convert()` resolved every target zone once per input rather than once per call, so a
  five-instant by ten-zone grid ran the resolver fifty times.
- The picker's embedded JSON is hex-escaped, so a translated country name or a custom label template
  cannot close the `<script>` element early.
- The `Chrono` facade's docblock omitted `present()` and `convert()`.
- The package's own `TestCase` bound `ClockInterface` but not `Clock`, and did not rebuild the
  singletons already made from the old clock. It now uses the shipped `FreezesChronoTime`, which
  does both — freezing by hand there meant the helper consumers are told to use was never exercised.

### Changed

- `Timezone::at()` takes nullable policies and falls back to the application's configured pair, so
  `dst.on_gap = throw` reaches call sites written before anybody thought about daylight saving. An
  explicit argument still wins for that call.
- `TimeConverter` defaults its date and offset formats to `display.*` rather than to its own
  literals, so a converted time and a picker label render the same way.
- `catalogue.sort` accepts a `-` prefix to reverse the order.

### Performance

- `Timezone` construction resolves its kind through a hash rather than scanning the 419-entry
  identifier list, turning a full collection build from ~175,000 string comparisons into 419 lookups.
- The abbreviation enum builds `listAbbreviations()` once per process instead of once per method
  call; the identifier enum does the same for the canonical list.
- Country names in a picker resolve once per locale and code rather than once per zone.

## [0.1.0] - 2026-08-11

Initial public release.

### Added

- **Timezone catalogue** — a `Timezone` value object, a fluent `TimezoneQuery`, and a repository
  over PHP's tz database with an optional PSR-16 caching decorator whose keys self-invalidate on a
  tzdata change.
- **Resolution** — a nine-strategy chain turning identifiers, deprecated aliases, UTC offsets,
  Windows ids, country codes, locales, abbreviations and city names into a canonical identifier.
  Ambiguous input is reported with alternatives rather than guessed.
- **Daylight saving** — transition scanning plus `GapPolicy` and `AmbiguityPolicy` for the two
  wall-clock readings a year that name no instant, or two. Defaults reproduce PHP's own behaviour.
- **Temporal value types** — `LocalDate`, `TimeOfDay`, `YearMonth`, `MonthDay` and `Duration`, for
  the questions `DateTimeImmutable` cannot answer without lying.
- **Conversion** — a fluent converter answering "what time is that, over there?" for one instant or
  many, in one zone or many.
- **Presentation** — a builder producing `<optgroup>`-ready arrays, API payloads, objects or JSON
  from one description, grouped by continent, country or offset.
- **Formatting** — machine formats that never localise, human formats resolved through ICU
  skeletons, and parsing that closes the `createFromFormat` timezone trap.
- **Humanised time** — relative phrasing built on `MessageFormatter`, so locales with more than two
  plural categories are correct. English, Swahili, Arabic and French built in.
- **Laravel integration** — service provider, `Chrono` and `Timezones` facades, published config,
  helpers, an Eloquent cast, seven validation rules, four Artisan commands, translations, and a
  progressively-enhanced timezone picker with vanilla-JS search.
- **Generated data** — the IANA, legacy and abbreviation enums, the `Tz` constants class, the
  `laranail/enumerator` bridge and the curated alias map, all regenerated from the live database and
  guarded by a byte-for-byte sync check in CI.

### Notes

- Case names in the generated `Timezone` enum match `laranail/package-tools`, so migrating is a
  one-line `use` change. See [UPGRADING.md](UPGRADING.md).
- Calendars, recurrence, intervals, reporting periods, business days and astronomy are planned for
  `v0.2` and `v0.3`.

[Unreleased]: https://github.com/laranail/chrono/compare/v0.1.11...HEAD
[0.1.11]: https://github.com/laranail/chrono/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/laranail/chrono/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/laranail/chrono/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/laranail/chrono/compare/v0.1.0...v0.1.8
[0.1.0]: https://github.com/laranail/chrono/releases/tag/v0.1.0
