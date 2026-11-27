# openflexo-capella — Capella technology adapter

**Status:** POC <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Meant to connect FML to Capella models; it is still the unspecialized XX template (lines of a text file), with no active model slot.

| | |
|---|---|
| Technology | Capella models (not implemented yet) |
| Libraries | none |
| Family | `DOC` · `R` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `XXTextResourceFactory` (.txt) |
| Test resource center | `http://www.openflexo.org/test/capella` |

## FML surface

No model slot is declared yet.

## Example

Scripts: `capella-ta-test-rc/…/FML/AutomatedTests/`.

## Modules

| Module | Content |
|---|---|
| `capella-ta` | adapter, model slots, resources, domain model, dictionaries |
| `capella-ta-ui` | controller, icons, module views, inspectors |
| `capella-ta-test` | tests |
| `capella-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-capella:capella-ta-test:cleanTest :openflexo-capella:capella-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`CAPELLA-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`CAPELLA-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-capella/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
