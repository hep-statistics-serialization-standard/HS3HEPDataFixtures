# HS3 HEPData Fixtures

The HS3 documents published on [HEPData](https://www.hepdata.net) as a suite for the
[HS3 test suite runner](https://github.com/hep-statistics-serialization-standard/HS3TestSuiteCode):
real analyses, mostly written by older versions of ROOT, with the values every backend
is compared against.

The fixtures, `hepdata.json`, the patches and the fit settings come from
[root-project/root#24228](https://github.com/root-project/root/pull/24228) by
Carsten Burgard.

## Layout

```
manifest.json                                       index of all fixtures (generated)
hepdata.json                                        where each document is on HEPData, and its sha256
patches/<test_id>.json                              JSON Patch (RFC 6902) of a document, with its reason
fixtures/ins<inspire>/<test_id>/metadata.json       provenance and scan specs
fixtures/ins<inspire>/<test_id>/expected.json       frozen expected values (generated)
fixtures/ins<inspire>/<test_id>/hs3.json            the document — downloaded, not committed
fit_settings.json, .../expected_fit.json            fits; not run by the suite yet
```

One fixture per HS3 document, grouped by the INSPIRE id of its analysis. `test_id` is
`ins<inspire>_r<HEPData resource>_<file name>`.

The documents stay on HEPData (about 250 MB). `hepdata.json` pins each one as published
(`source_sha256`); `manifest.json` pins `hs3.json` as the suite reads it, which differs
only for a patched document.

## Running

With `HS3TestSuiteCode` checked out next to this repository:

```sh
pip install -e '../HS3TestSuiteCode[hepdata]'
python ../HS3TestSuiteCode/tools/fetch_hepdata.py fetch --root . [--select <regex>] [--offline]
python -m hs3suite run --root . --backend <module[:Class]> [--test-id <test_id> ...]
```

`fetch` keeps downloads in `.cache/` and does not download them again. A selection of
fixtures runs without the others on disk.

## New documents

```sh
python ../HS3TestSuiteCode/tools/fetch_hepdata.py scrape --root .
```

asks HEPData for HS3 resources that `hepdata.json` does not list, adds them and writes
a skeleton `metadata.json` each. `expected.json` and the manifest entries are then
generated with `tools/build_manifest_and_expected.py` and a reference backend.

The expected values are the ones the reference backend computed when a fixture was
generated. They have not been compared with the published results of the analyses yet.
