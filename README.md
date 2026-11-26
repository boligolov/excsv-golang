# excsv-golang

> [!IMPORTANT]
> **This repository is read-only and no longer maintained.** ExCSV continues as [Text Tables](https://texttables.dev) (`.txtab`), and its Go implementation now lives in **[boligolov/txtab-golang](https://github.com/boligolov/txtab-golang)**. Text Tables is a new format, not a newer version of ExCSV: its tools do not read `.excsv` files.

**Website:** [excsv.dev](https://excsv.dev)

Go reference implementation of **excsv-cli** — a command-line tool and library for [ExCSV](https://github.com/boligolov/excsv) v0.6 (Extended CSV).

> **Alpha.** The CLI is pre-1.0 and may change without notice — command names, flags, and exit behaviour are not stable across releases yet. Pin a version in scripts and check release notes before upgrading.

Supports **plain** (`.excsv`, `.ecsv`, `.extsv` sidecars), **JSON** (`.excsv.json`), **row ZIP** (`.excsv.zip`, `.ecsv.zip`), and **pack** (`.excsv.pack.zip`).

## Requirements

- Go 1.22+
- Python 3 (optional — regenerate zip test fixtures upstream)

## Build

```powershell
# Windows (PowerShell)
.\makefile.ps1 build-all

# Git Bash / WSL / macOS / Linux
make build-all
```

Binaries land in `bin/` (see `Makefile` / `makefile.ps1`).

## Test fixtures

The fixture corpus lives under `test/fixtures/` and is **not committed** to this repo (see `.gitignore`). CI and local tests expect it to be present.

**Authority:** [boligolov/excsv](https://github.com/boligolov/excsv) — manifest at `fixtures/fixtures.yaml`, files under `fixtures/plain/`, generated `fixtures/zip/` and `fixtures/pack/`.

### Download (recommended)

Sync spec snapshots, the manifest, and every file referenced by the manifest (`id` + `data_sibling`):

```powershell
.\scripts\sync-upstream.ps1
# or:
.\makefile.ps1 sync-upstream
```

```bash
./scripts/sync-upstream.sh
# or:
make sync-upstream
```

Partial sync:

| Command | Gets |
| --- | --- |
| `.\makefile.ps1 sync-specs` | `docs/downloaded/README.md`, `guide/`, `implementation/`, plan snapshots + `test/fixtures/fixtures.yaml` |
| `.\makefile.ps1 sync-fixtures` | Fixture bytes only (needs `fixtures.yaml` already) |
| `.\scripts\sync-upstream.ps1 -SpecsOnly` | Same as sync-specs |
| `.\scripts\sync-upstream.ps1 -FixturesOnly` | Same as sync-fixtures |

After sync you should have (among others):

```
test/fixtures/fixtures.yaml
test/fixtures/plain/valid/*.excsv
test/fixtures/plain/invalid/*.excsv
test/fixtures/zip/valid/*.excsv.zip
test/fixtures/zip/invalid/*.excsv.zip
test/fixtures/pack/valid/*.excsv.pack.zip
test/fixtures/pack/invalid/*.excsv.pack.zip
```

Sidecar pairs also pull sibling `.csv` / `.tsv` files listed as `data_sibling` in the manifest.

### Full upstream tree (optional)

CI clones the entire `fixtures/plain` tree from upstream and generates `zip` + `pack`. Equivalent locally:

```bash
git clone --depth 1 https://github.com/boligolov/excsv.git /tmp/excsv-spec
cp /tmp/excsv-spec/fixtures/fixtures.yaml test/fixtures/
cp -r /tmp/excsv-spec/fixtures/plain test/fixtures/
python3 /tmp/excsv-spec/fixtures/generate/make_zip_fixtures.py
python3 /tmp/excsv-spec/fixtures/generate/make_pack_fixtures.py
cp -r /tmp/excsv-spec/fixtures/zip test/fixtures/
cp -r /tmp/excsv-spec/fixtures/pack test/fixtures/
```

More detail: [`docs/sources_and_specifications.md`](docs/sources_and_specifications.md).

## Testing

**Prerequisite:** fixtures synced (see above).

### Library + manifest (default)

Runs `pkg/excsv` tests against `fixtures.yaml` — same expectations as upstream (parse ok/fail, error kinds, sidecar profiles):

```powershell
.\makefile.ps1 test
# or:
go test ./...
```

```bash
make sync-upstream && make test
```

### Compiled CLI against fixtures

Builds `bin/excsv` if needed, then runs `excsv validate` on every `plain/*`, `zip/*`, and `pack/*` manifest entry:

```powershell
.\makefile.ps1 build
go test ./internal/cli -run TestCLIValidateFixtures -count=1
```

### Manual spot-check

```powershell
.\bin\excsv.exe test\fixtures\plain\valid\020_canonical_full_small.excsv validate
.\bin\excsv.exe test\fixtures\plain\invalid\017_checksum_mismatch.excsv validate   # exit 2
.\bin\excsv.exe test\fixtures\plain\valid\037_sidecar_csv_sibling.excsv info
.\bin\excsv.exe test\fixtures\plain\valid\037_sidecar_csv_sibling.csv info      # discovers .excsv sidecar
.\bin\excsv.exe test\fixtures\plain\valid\020_canonical_full_small.excsv export json -o tmp\020.excsv.json
```

When upstream adds or changes fixtures, re-sync then re-run both test paths:

```powershell
.\makefile.ps1 sync-fixtures
.\makefile.ps1 test
go test ./internal/cli -run TestCLIValidateFixtures -count=1
```

## Continuous integration

GitHub Actions:

| Workflow | Trigger | Result |
| --- | --- | --- |
| **CI** (`.github/workflows/ci.yml`) | push / PR → `main` | `go test ./...` with upstream fixtures |
| **Release** (`.github/workflows/release.yml`) | tag `v*` (e.g. `v0.0.3`) | test + cross-compile 6 platforms + GitHub Release: `excsv-{os}-{arch}.zip` + `SHA256SUMS.txt` |

Version stamped into binaries: latest `v*` tag via `git describe`, or `internal/cli/version.go` when untagged.

**Cut a release:**

```powershell
git tag v0.0.3
git push origin v0.0.3
```

No secrets required — `GITHUB_TOKEN` publishes the release automatically.

## Usage

Use `.\bin\excsv.exe` locally, or `excsv` if on your `PATH`.

```powershell
# Validate (schema-only by default; --with-data for cells, rows=, checksum=, #%)
excsv data.excsv validate
excsv data.excsv validate --with-data
excsv data.excsv validate --with-data --column amount
excsv archive.excsv.zip validate

# Repair derived metadata in place
excsv data.excsv fix
excsv data.excsv fix --only format
excsv data.excsv fix --only agg,checksum --dry-run

# Summary
excsv data.excsv info

# Convert CSV/TSV → ExCSV (or re-encode an existing document)
excsv data.csv convert -o data.excsv
excsv data.tsv convert -o data.extsv --format sidecar
excsv data.excsv convert --delim tab -o data.extsv

# Data section
excsv data.excsv data print -o data.csv               # strip equivalent
excsv data.excsv data print --limit 20 --select id,amount
excsv data.excsv data get 0 amount
excsv data.excsv data append --row "3,9.50"
excsv data.excsv data sort --by amount:desc

# Schema / metadata
excsv data.excsv column list
excsv data.excsv column set amount --attr type=decimal --attr unit=USD
excsv data.excsv column set total --attr type=decimal --attr formula="price * quantity"
excsv data.excsv column rename amt amount     # also rewrites formula=, #chart, #note/#link, link=, #fk
excsv data.excsv column materialize total     # writes the computed values into the data
excsv data.excsv column dematerialize total   # drops them again, keeps formula=
excsv data.excsv agg update sum
excsv data.excsv header list          # read-only
excsv data.excsv header rows
excsv data.excsv meta set author --value "author@example.com"
excsv data.excsv sql dialect set postgres

# Notes and links (v0.6)
excsv data.excsv note add --row 2 --col amount --text "Refund pending" --author alex@example.com
excsv data.excsv note add --col email --text "Imported from the old CRM"   # column note
excsv data.excsv note list
excsv data.excsv column set order_id --attr link="https://crm.example.com/orders/{$}"
excsv data.excsv link set --key 1042 --col invoice --href "https://billing.example.com/inv/A-77"
excsv data.excsv link check                          # unsafe schemes, unresolved, duplicates

# Export (never modifies FILE)
excsv data.excsv export json                          # v0.6 JSON form → stdout
excsv data.excsv export json -o data.excsv.json       # same document, .excsv.json encoding
excsv data.excsv.json convert -o data.excsv          # JSON form → canonical text (0.0.7+)
excsv data.excsv export csvw --url data.csv -o data.csv-metadata.json

# Pack / ZIP
excsv data.excsv pack create -o data.excsv.pack.zip
excsv data.excsv.pack.zip pack table list
excsv data.excsv zip wrap -o data.excsv.zip
excsv data.excsv.zip zip unwrap -o data.excsv
```

**Pattern:** `excsv [flags] FILE <command> …`. Full map: [`docs/cli_commands_map.md`](docs/cli_commands_map.md).

**JSON:** `export json` writes the normative v0.6 document encoding (`.excsv.json`) — a bijection with the text form except `##` human comments, which are reported on stderr. Defaults to stdout; `-o` writes a file. Works on plain, sidecar, row ZIP, and pack. Since 0.0.7 every command also **reads** the JSON form (detected by content: a top-level object with an `"excsv"` member) with the same checks and warning codes as its text twin, so `excsv data.excsv.json validate` works and `convert -o data.excsv` writes the canonical text. JSON-only problems fail with `json_malformed`. Pack documents (`tables`) are export-only for now.

**Computed columns:** `#column formula=` declares a value derived from other columns instead of stored data — virtual (zero storage) until `column materialize` writes it in; `column dematerialize` drops the cached values again without losing `formula=`. Works the same way on plain, row ZIP, and pack; on a sidecar it writes a new inline file instead (`-o`, or a `<name>.materialized.excsv` default) since the sidecar and its referenced CSV are never rewritten.

**Notes and links:** `#note` pins a remark to a cell, row, column, or the table; `link=` on `#column` is a URL template (`{$}` this cell, `{name}` another column, `{N}` an index with `header=0`); `#link` links one cell, overriding the template. `note add --row N` writes `key=` instead when the table has an id column (`role=id`, else `unique=1`), so the note survives sorting; `data sort` renumbers any remaining `row=` anchors. Only `http`/`https`/`mailto` render as links, checked after substitution — `link check` lists everything else. Unresolved lines only warn and are kept on rewrite. Adding a note or link to an older file raises its `version=` to 0.6.

**Renaming a column:** `column rename OLD NEW` rewrites every by-name reference — `#column`, the header cell (refreshing `checksum=`), `formula=`, `#chart` channels, `#note`/`#link` `col=`, `{OLD}` in `link=` templates, and a pack's `#fk`. `#$` SQL and `#chart-vega:` payloads are only reported. On a sidecar the referenced CSV stays untouched; its header text is kept as `title=OLD`.

**Sidecar:** `excsv sales.csv …` auto-discovers `sales.excsv` / `.extsv`; data writes also update the referenced CSV.

**Row ZIP:** `info` / `header` / `meta` / `sql` / `header rows` / `column list` read the archive comment; `validate --with-data` / `data print` / `fix` / `export json` decompress the inner `.excsv`.

**Flags:** `--strict` (default), `--lenient`, `--clean-human-comments`, `--zip-password`, `--expect-profile` (`stub` | `sidecar` | `sidecar_strict`).

## Library

```go
import "github.com/boligolov/excsv-golang/pkg/excsv"

res, err := excsv.ParseFile("data.excsv", excsv.StrictOptions())
if err != nil {
    // handle *excsv.ParseError
}
doc := res.Doc
```

Opening `sales.csv` with a sibling `sales.excsv` loads the sidecar automatically. Set `ParseOptions.ExpectProfile` when you need sidecar-specific errors (e.g. missing `reference=`).

Package layout:

```
cmd/excsv/           CLI entry point
internal/cli/        Cobra commands + CLI fixture tests
internal/fixtures/   Manifest loader (shared by library + CLI tests)
pkg/excsv/           Core parser and serializer
pkg/excsv/zip/       Row ZIP container
test/fixtures/       Fixture corpus (gitignored; sync from upstream)
docs/downloaded/     Spec hub + guide/ + implementation/ (gitignored; sync from upstream)
```

## Status

| Wave | Scope | Status |
| --- | --- | --- |
| 1 | Plain `.excsv` parse, convert, data, schema, sidecar | Done |
| 2 | Row `.excsv.zip` read/write, zip CLI, password | Done |
| 3 | Pack, grouped CLI (v0.0.2+), validate/fix, export json/csvw, rich `info` | Done |
| 4 | Computed columns (v0.5): `formula=`/`materialized=`, `column materialize`/`dematerialize` | Done |
| 5 | Charts: `#chart` / `#chart-vega:` parse, validate, round-trip, JSON `charts` (library); `excsv chart` renderer | Library done; CLI not yet |
| 6 | Notes and links (v0.6): `#note`, `link=`, `#link` — parse, resolve (`row=`/`key=`), template encoding, scheme check, JSON `notes`/`links`, ZIP comment priority, `row=` kept in sync on sort, `col=`/`{name}` on `column rename`; `note` / `link` CLI groups | Done (`.xlsx` interop n/a: no xlsx export) |
| 7+ | Streaming, diff, DDL generation from `#column` | Not yet |

## License

See [LICENSE](LICENSE).

## Credits

Initial implementation assisted by **Claude Opus 4.8** (Cursor).
