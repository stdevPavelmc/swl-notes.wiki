# Contributing

Code, translations, testing, documentation and ideas are all welcome. The repository is
<https://github.com/stdevPavelmc/swl-notes>.

The full design, in Spanish, is in
[`IDEA.md`](https://github.com/stdevPavelmc/swl-notes/blob/develop/IDEA.md): it is the source of
truth. Read the relevant section before changing behaviour. Notes for contributors (and coding
agents) are in
[`AGENTS.md`](https://github.com/stdevPavelmc/swl-notes/blob/develop/AGENTS.md).

## Branches and pull requests

- **`develop`** is where all work happens. Base your branch on `develop` and send your **pull
  request to `develop`**.
- **`main`** holds released versions only; `develop` is merged into it when a version is ready.
- Every push to `develop` and every pull request is linted, tested and built into a development
  package (`<version>~dev<n>+g<commit>`), kept as an artifact.

## Changelog

[`CHANGELOG.md`](https://github.com/stdevPavelmc/swl-notes/blob/develop/CHANGELOG.md) follows
[Keep a Changelog](https://keepachangelog.com). Every user-visible change goes under
`## [Unreleased]` (Added, Changed, Fixed, Removed, Database) **in the same commit**.

## Build and test

You need `make` and Docker, with your user in the `docker` group.

```bash
make            # build dist/swl-notes_<version>_all.deb in Docker (tests and lintian included)
make test       # run the tests in Docker
make run        # run the app from the source tree
```

A quick local run of the tests:

```bash
PYTHONPATH=src QT_QPA_PLATFORM=offscreen python3 -m pytest -q -p no:cacheprovider tests/
```

Rules for changes:

- Tests never use the network, a real radio or a real sound device.
- CAT is receive only: never send PTT or any transmit command.
- Nothing is ever sent or posted by the program: email and social networks open drafts.
- Database migrations are idempotent, run in a transaction and bump the schema version.
- Every user-visible string goes through `tr()` and gets its Spanish translation.

## Translations

The interface is written in English, with a Spanish translation. More languages can be added
without touching the code: SWL Notes finds the installed translations and offers them in
⚙ → Listener → *Interface language*.

- **Update a translation:** run `make i18n` to refresh `translations/*.ts` with the new strings of
  the code, translate every `type="unfinished"` entry, then build with `make`.
- **Add a language:** generate its `.ts` file with `make i18n` (or copy an existing one), translate
  it with Qt Linguist (or a platform such as Weblate) and run `make`.

User data (stations, comments, languages typed in) and technical abbreviations (`UNID`, `SINPO`,
`AM/FM/CW/LSB/USB`, `MW`, `49m`, and the `d` and `z` of session labels) are not translated.

## Credit

[`AUTHORS.md`](https://github.com/stdevPavelmc/swl-notes/blob/develop/AUTHORS.md) credits everyone
who helped. You are added under **Contributors** when your pull request is merged, or when the
maintainer names you as a contributor. To be added, mention it in an issue or in your pull request.

## Versions and releases

- **Semantic versioning** `MAJOR.MINOR.PATCH`, bumped in every commit that changes the program:
  - PATCH (1.0.0 → 1.0.1): a fix, a CI or build tweak, or a tweak to a feature already committed;
  - MINOR (1.0.0 → 1.1.0): a new feature, in the commit that adds it;
  - MAJOR (1.6.67 → 2.0.0): a breaking change, such as a new platform (Windows, macOS, Android…)
    or a data folder that no longer works as before.

  The version is written only in `src/swl_notes/__init__.py`; the same commit adds its
  `## [x.y.z] - date` section to `CHANGELOG.md`. The build fills it in everywhere else. See
  `AGENTS.md` in the repository for the details.
- A push to `main` builds and tests the package on **amd64 and arm64** and prepares a **draft**
  GitHub release `v<version>` with the `.deb`, `SHA256SUMS`, the changelog sections and the commits
  since the previous release. The maintainer reviews and publishes it by hand.
