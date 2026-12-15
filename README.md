# cpu-engineering-samples

**Engineering-sample (ES) CPU catalog** for [GetTechAPI](https://github.com/GetTechAPI): Intel Q-spec and AMD OPN samples, each citing public sources.

**173 records** (Intel 127, AMD 46) · no tagged release yet; the first will be `data-YYYY.MM.DD` ·
[site](https://gettechapi.github.io/cpu-engineering-samples/)

![records](https://img.shields.io/badge/dynamic/json?url=https://gettechapi.github.io/cpu-engineering-samples/summary.json&query=%24.count&label=records)
![release](https://img.shields.io/github/release-date/GetTechAPI/cpu-engineering-samples?label=last%20release)
[![validate-data](https://github.com/GetTechAPI/cpu-engineering-samples/actions/workflows/validate-data.yml/badge.svg)](https://github.com/GetTechAPI/cpu-engineering-samples/actions/workflows/validate-data.yml)
&nbsp;Data: **CC-BY-SA 4.0** · Code: **MIT**

## Quick start

```bash
curl -s https://gettechapi.github.io/cpu-engineering-samples/summary.json
```

returns the record count, the data version, the release it was built from and when it was built. Every record, as one summary row each:

```bash
curl -s https://gettechapi.github.io/cpu-engineering-samples/catalog.json
```

For the full records:

```bash
git clone --depth 1 https://github.com/GetTechAPI/cpu-engineering-samples.git && cd cpu-engineering-samples
ls data/cpu/
```

No key is needed. Please cache responses.

## What is in it

One JSON file per engineering sample at `data/cpu/<manufacturer>/<year>/<segment>/<slug>.json`. A record names the sample by Intel Q-spec (`qspec`) or AMD OPN (`opn`) and has stepping, cores, clocks, cache, TDP, socket, `markings` and `source_urls`. An unknown value is `null`.

| Segment | Records |
|---|---:|
| desktop | 100 |
| laptop | 37 |
| server | 27 |
| hedt | 9 |

Slugs identify the **sample** (`intel-qxlb`, `amd-100-000000665-21-n`), not the retail name. `retail_equivalent` is an optional [TechAPI](https://github.com/GetTechAPI/TechAPI) CPU slug; it opens as `https://gettechapi.github.io/TechAPI/v1/cpus/<slug>/index.json`.

### Scope

Retail and production CPUs live in [**TechAPI**](https://github.com/GetTechAPI/TechAPI) under `data/cpu/`. This repository holds engineering samples only. Qualification samples (QS) are also out of scope. It is a **prototype** holding area for publicly documented ES parts, so they never mix into the official catalog.

| Belongs here | Belongs in TechAPI |
|---|---|
| Engineering samples (`sample_class: es`) | Retail / production SKUs |
| Intel Q-spec ES, AMD OPN ES | QS / qualification samples |
| Public third-party listings | Official product pages as source of truth |

ES processors are pre-production parts. They are not for sale and not warranted, and this dataset is **not** an Intel or AMD product. Records cite already-public sources only. No NDA material.

## Downloads

| File | Size | Contents |
|---|---:|---|
| [`catalog.json`](https://gettechapi.github.io/cpu-engineering-samples/catalog.json) | 86 KB | Every record as one summary row: slug, name, identifiers, stepping, cores, retail equivalent, sources |
| [`summary.json`](https://gettechapi.github.io/cpu-engineering-samples/summary.json) | < 1 KB | `count`, `version`, `release`, `generated_at` |
| [`history.json`](https://gettechapi.github.io/cpu-engineering-samples/history.json) | 2 KB | Record count after each data commit |

The full records are the repository at a release tag. Clone it, or download `https://github.com/GetTechAPI/cpu-engineering-samples/archive/refs/tags/<tag>.zip`.

## Stability and versioning

Releases are tagged `data-YYYY.MM.DD` on `main`. The `v1` shape stays, and so does every slug, Q-spec and OPN. A removed slug is listed in the release that removes it. A field changes meaning only in a new major version. Details: [VERSIONING.md](VERSIONING.md).

## Found a mistake?

[Report a data correction](https://github.com/GetTechAPI/cpu-engineering-samples/issues/new?template=data_correction.yml) with a source URL, or [suggest a missing sample](https://github.com/GetTechAPI/cpu-engineering-samples/issues/new?template=data_addition.yml). Pick "engineering-sample CPUs" as the collection, and give the Q-spec or OPN. Only engineering samples are added. QS and retail parts belong in TechAPI.

## Projects using the data

Using this data in a project? Open an issue to be listed here. A project is listed only when its owner asks.

## Licence

Code is MIT ([LICENSE](LICENSE)). The records under `data/` are CC BY-SA 4.0 ([DATA_LICENSE.md](DATA_LICENSE.md)). Attribution line:

```text
Data from GetTechAPI / cpu-engineering-samples (https://github.com/GetTechAPI/cpu-engineering-samples), CC BY-SA 4.0
```

## Contributing

Read the [organisation's contributing guide](https://github.com/GetTechAPI/.github/blob/main/CONTRIBUTING.md). Rules specific to this repository:

- Open a PR against `develop` with a new or updated JSON file.
- `sample_class` must be `es`.
- Include `qspec` (Intel) and/or `opn` (AMD).
- Give at least one public URL in `source_urls`. No NDA material.

### Self-check

```bash
python -m app.validate
python -m pytest -q
```

The validator uses the Python standard library. QS, retail and production `sample_class` values fail the build.

### Layout

```text
data/cpu/<manufacturer>/<year>/<segment>/<slug>.json   # one ES record per file
app/validate.py              # stdlib validator; rejects QS/retail
app/ingest/classify.py       # offline es / qs / retail / unknown classifier (python -m app.ingest)
app/ingest/from_table.py     # writes ES records from a local JSON/JSONL table
site/build.py                # writes site/catalog.json, summary.json and history.json
site/index.html              # static index (GitHub Pages), with llms.txt and robots.txt
tests/                       # pytest: validator, classifier, table ingest
.github/workflows/
  validate-data.yml          # validator + tests on PRs and pushes to develop/main
  final-check.yml            # label-triggered check with one TechEngineBot comment
  deploy-pages.yml           # builds site/ and deploys Pages from main
```

The three JSON files under `site/` are build output and are not committed. `summary.json` carries `count`, `version` (`v1`), `release` (the newest `data-*` tag in the build, or `null`) and `generated_at`. TechAPI's site reads it for the record count.

### Collection

Intake is **classify-then-write**. A candidate is `es`, `qs`, `retail` or `unknown`. Only `es` may become a JSON file. QS and retail stay out; `unknown` is for human review.

```bash
python -m app.ingest path/to/candidate.json
```

It prints the classification as JSON and writes nothing, and uses no network. Identifier rules:

- Intel S-spec → retail.
- Intel Q-spec with an early stepping, low clocks or "Intel Confidential" → es.
- Intel Q-spec labelled QS, or a mature stepping with retail clocks → qs.
- AMD `100-00000…` or "Eng Sample" → es.
- AMD historical `Z…` OPN → qs.

To turn a local table into records, run the table ingest:

```bash
python -m app.ingest.from_table path/to/table.json --dry-run
python -m app.ingest.from_table path/to/table.json
```

The table is a JSON array or JSONL, one object per row. Each row is classified, and `es` rows are written to `data/cpu/<manufacturer>/<year>/<segment>/<slug>.json`. `year` comes from the row's `year` or `first_seen_date`, and `segment` defaults to `desktop`. These rows are skipped and listed in the printed summary:

- rows that classify as `qs`, `retail` or `unknown`
- rows whose slug already exists

`--dry-run` prints the same summary without writing. The exit code is 1 when a row has no usable slug. Run `python -m app.validate` afterwards.

Crawlers come later. This classifier is the gate.

### Branching (git-flow)

| Branch | Role |
|---|---|
| `main` | Released state. Pages deploys from here. |
| `develop` | Integration. Default branch. |
| `feat/*`, `data/*`, `fix/*`, `ci/*`, `docs/*`, `chore/*` | Short-lived branches cut from `develop`. |

A release is a PR from `develop` to `main`. Open work PRs **against `develop`**. Pull requests are opened by hand. Nothing here runs on a schedule, and no workflow opens, approves or merges one.

### Final check

A maintainer adds the `final-check` label to an important PR. The `final-check` workflow runs the validator, the tests and the static index build on the PR merged into its base. **TechEngineBot** then leaves one comment with the verdict and the records the PR changes. Adding the label again edits that comment. Only the comment job sees `TECHENGINEBOT_TOKEN`, a fine-grained TechEngineBot token with Pull requests: read and write. Without it, the verdict appears only in the job summary.
