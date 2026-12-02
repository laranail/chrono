# Generated data

Five artefacts derived from the live tz database, and the check that stops them going stale.

## What is generated

| File | Contents |
|---|---|
| `Core/Enums/Timezone.php` | 419 canonical identifiers |
| `Core/Enums/TimezoneLegacy.php` | 179 backward-compatible identifiers |
| `Core/Enums/TimezoneAbbreviation.php` | 144 abbreviations |
| `Core/Timezone/Support/AliasMap.php` | 128 alias → canonical pairs |
| The country index | Built at runtime from `getLocation()`, not committed |

All are excluded from Pint and Rector. A reformatter touching them would put the committed file and
the generator permanently at odds.

## Regenerating

```bash
php tools/generate-alias-map.php
php tools/generate-enums.php
```

## The check

```bash
composer sync-check
```

Re-runs every generator in check mode and compares byte for byte. It runs in the static-analysis
workflow, so a pull request cut against stale data cannot merge.

### It only means something on the right database

Byte-for-byte parity is a statement about one tz release. Run the same comparison on a host carrying
a different one and it reports a difference no commit caused — which is how a real gate becomes a red
build everybody learns to ignore.

So the release the files were generated against is committed, in `resources/tzdata-version.txt`,
written by the generators themselves rather than by hand. The check compares that against the
running database and distinguishes two failures that look alike and are not:

| | Meaning |
|---|---|
| **The data is stale** | The generators produce something else *on the right database*. Regenerate and commit. |
| **The host cannot tell** | The database is not the one the files describe. Nothing is being checked. |

The second is fatal in CI and merely reported elsewhere. In CI it means the pin has broken and the
gate has silently stopped running, which is worth failing over. On a contributor's laptop it means
their PHP bundles a different release — normal, and not theirs to fix:

```
sync-check skipped.

This host carries tzdata 2026.3; the generated files were built against 2026.1.
Byte-for-byte comparison across two releases reports a difference that no commit caused,
so it is not run here.
```

### Running the real check locally

Your PHP almost certainly bundles a different release, so `composer sync-check` reports and stops
rather than comparing across two databases.

The container carries the right one and changes nothing on your machine:

```bash
make docker-sync-check
make docker-test
make docker-sync        # regenerate against the pinned release
```

It reads the pinned release out of `resources/tzdata-version.txt` at build time rather than
restating it, and **fails to build** if the extension does not then report that release — an image
that quietly carried the wrong database would make every check inside it skip, which looks identical
to passing. It is a development environment: nothing is published to a registry, and using
`laranail/chrono` never requires it.

> Alpine's `icu-libs` ships the root locale only. Without `icu-data-full` the `intl` extension loads,
> every call succeeds, and `de_DE` renders `June 15, 2026` — English, with no error anywhere. The
> image installs it; the point is that a missing translation which returns English is far worse than
> one that throws, and it is exactly the failure this package exists to notice.

Or install the release on your own PHP, which two commands do:

```bash
pecl install timezonedb-2026.6
echo 'extension=timezonedb.so' > "$(php-config --ini-dir)/99-timezonedb.ini"
```

Delete that `.ini` to go back to the database your PHP ships. A PHP built without PEAR has no
`pecl` command (the official PHP 8.6 Docker images are one); there, build the release tarball with
`phpize`, `./configure`, `make` and `make install`, as `docker/Dockerfile` does. The skip message prints both commands
with the currently pinned release substituted in, so it stays right as the pin moves.

Worth doing if you touch the generators or the alias map; unnecessary otherwise, since CI runs it on
every push.

### How CI gets the right database

Ubuntu's PHP — and the official Docker images, and Debian's — is built `--with-system-tzdata`, so it
reads `/usr/share/zoneinfo` and `timezone_version_get()` returns the literal `0.system`. There is no
release to compare against, and for a while that meant this gate quietly skipped on every CI run.

The canonical jobs — the suite and static analysis — **run inside the development container**, so
they carry the pinned release by construction. There is no extension to thread through and no way for
the gate to skip while still reporting green. It is the same image `make docker-test` builds, which
is the point: a contributor's run and CI agree on the PHP build, the extensions, the tz release and
the ICU version.

ICU matters more than it looks. Every localised zone name and every human date format comes from it,
and its output moves between major versions — a suite passing on ICU 78 locally and running on ICU 74
in CI is two suites wearing one name.

Every job runs there — tests, static analysis, the weekly drift check, the audit and the release.
Nothing in CI installs PHP any more.

What that costs is worth stating: CI no longer proves the package works on Debian's PHP, on glibc, or
on any ICU but the image's. The trade was made deliberately — a green tick and a green local run
meaning the same thing was judged worth more than breadth CI was only sampling anyway — but a
regression that shows up off-Alpine would now reach a release rather than a pull request.

One source of truth, deliberately. An earlier version wrote the release into each workflow, which
made regenerating and pinning two acts that had to agree — and the half that gets forgotten there is
invisible, because CI then compares the data against a database that is not the one it describes.
Reading the file makes that structurally impossible rather than merely checked.

It also made the automated bump possible at all: the default `GITHUB_TOKEN` is not permitted to push
changes to `.github/workflows/*`, so a bump that had to edit three of them could do everything except
the last step.

### Moving it is automated

Two-part acts get half-done, and the half that gets forgotten here is invisible. A weekly
`tzdata-bump.yml` does both or neither:

1. compares the pin against what PECL publishes, and stops if they match;
2. loads the newer database and **refuses to continue** unless PHP confirms it;
3. regenerates, and moves every workflow pin with it;
4. runs the suite, `sync-check` and `lint` **against the new release**;
5. opens a pull request describing what actually changed — whether any identifier, abbreviation or
   alias moved, or whether the release only altered transition rules.

Step 4 is there because proposing an unverified bump would be worse than proposing none, so the proof
happens in the bump job and the pull request says so. The pull request then runs CI as well: the
branch and the pull request come from the maintainer-owned Refresh Bot GitHub App, through a token
minted per run from the organisation-level `REFRESH_APP_CLIENT_ID` and `REFRESH_APP_PRIVATE_KEY`. A
pull request opened with the workflow's own `GITHUB_TOKEN` starts no workflows, so `main`'s required
checks would never report on it. If the app cannot open the pull request, the job files an issue
linking the pushed branch instead.

Run it early with `gh workflow run tzdata-bump.yml`.

## Why the alias map is curated

It cannot be derived, and it cannot be read from either library. `new DateTimeZone('Asia/Calcutta')
->getName()` returns the alias unchanged, and `IntlTimeZone::getCanonicalID('Asia/Calcutta')`
returns `'Asia/Calcutta'` as well. `getIanaID()` fatals on older ICU builds.

So the generator works in three passes:

1. Fingerprint every canonical zone by its 1970–2038 transition history. An alias is an exact link,
   so its target must share that fingerprint.
2. Where several zones share one — and they often do — narrow by the country code both carry, then
   by identical coordinates.
3. Where that still leaves more than one, take the curated answer, which follows the IANA `backward`
   file.

Every emitted pair is then **re-validated** against the rule that defines an alias: identical rules.
A curated entry that is merely plausible fails the build rather than shipping.

Two subtleties the generator encodes:

- Validation compares rules *without* the abbreviation. `GMT` and `UTC` are the same instant forever
  and IANA links one to the other, yet they report different abbreviations; a stricter comparison
  would reject a pair that is correct by definition.
- `Etc/*`, `CET`, `EST`, `MET`, `MST7MDT` and friends are excluded. They have no canonical target —
  they carry their own rules or are fixed offsets. So are `GMT`, `GMT+0`, `GMT-0` and `UCT`, which
  are abbreviation and offset zones rather than region zones, and return `false` from both
  `getTransitions()` and `getLocation()`.

## Case-name collisions

The generator refuses to write an enum where two identifiers normalise to one case name, since that
would be a fatal redeclaration. Across all 598 identifiers there are currently none.

## When the weekly job fires

A `tzdata.yml` workflow runs the decree-driven assertions weekly and opens an issue on drift.
Regenerate, review the diff, and record anything user-visible in the changelog — a changed alias
mapping or a removed identifier is a real upstream change.

It runs against the pinned `timezonedb` too, and fails outright if that pin did not load. A drift
detector that cannot measure should stop rather than report: run it on a `0.system` host and it will
announce drift every week while detecting none of it.

---

[← Docs index](../../README.md#documentation)
