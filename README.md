# Elenqora anchor

This repository publishes one file a day: the root hash of the Elenqora filing
reader's ledger at the end of that UTC day. It holds no filings, leads or
company data, only hashes.

Every lead the reader produces is written to an append-only, hash-chained ledger.
Each ledger row's hash covers the previous row's hash, so the last hash of a day
fixes everything recorded up to that moment. Publishing that hash here, in a
public commit with a date, lets anyone later confirm that a lead existed on that
date: given the ledger rows, recompute the chain and compare the result with the
hash in `anchors/YYYY-MM-DD.txt`.

Where the `.ots` file sits beside a day's file, the same hash is also timestamped
in the Bitcoin blockchain through OpenTimestamps (`ots verify anchors/YYYY-MM-DD.txt.ots`).

## Row hash

```
row_hash = sha256(prev_hash | seq | ts_utc | kind | subject | component | version | payload_json)
```

`|` is a literal vertical bar, `payload_json` is canonical JSON (sorted keys, no
spaces, UTF-8), and the first row's `prev_hash` is 64 zeros.

## Daily file

```
date_utc: 2026-12-08
ledger_seq: 3072
root_sha256: 4140868b...
scheme: sha256(prev|seq|ts|kind|subject|component|version|payload)
```
