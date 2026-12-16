# Versioning

What cpu-engineering-samples promises to the people and programs that use its data.

## Releases

A release is a merge of `develop` into `main`, tagged `data-YYYY.MM.DD` on the
`main` commit it describes, with a GitHub release whose notes list, one line per
change with its pull request:

- **Additions**: new ES records.
- **Removals**: every slug that stops existing.
- **Corrections**: changed values.
- **Statistics**: records and verified records, with the change.

Releases are made by hand by the maintainer. Nothing is released on a schedule.

## What stays

- **The `v1` shape.** `catalog.json`, `summary.json` and `history.json`, and the
  record files under `data/cpu/`, keep their names and structure for as long as
  the version is `v1`.
- **Slugs and identifiers.** A record's slug names one engineering sample, and
  so does its Intel Q-spec or AMD OPN. Neither is reused for a different sample.
  A slug that is removed or renamed is listed under Removals in the release that
  removes it, with the slug that replaces it when there is one.
- **Fields.** A field can be added at any time, so read records in a way that
  ignores fields you do not know. A field is removed, renamed or changes
  meaning only in a new major version (`v2`), announced in a release first.
- **Unknown values are `null`.** A missing value never becomes a guess.
- **Scope.** Every record is `sample_class: es`. QS and retail processors are
  never added; they belong in [TechAPI](https://github.com/GetTechAPI/TechAPI).

## What can change at any time

- The values of fields, when a source shows they were wrong (listed under
  Corrections). This includes `retail_equivalent`, a TechAPI CPU slug that
  follows TechAPI when it renames or removes a slug.
- Which records are `verified`.
- The validator, the site and the workflows; they are not part of the data.
