# listlocal-data

Prepared listing batches for listlocaldirectory.co.uk, loaded by the `import-listings-batch` edge function.

- Source: Overture Maps Foundation, Places theme, release 2026-11-18.0 (https://overturemaps.org). Licence: CDLA-Permissive-2.0 (some records ODbL via OpenStreetMap). Attribution: © Overture Maps Foundation, © OpenStreetMap contributors.
- `batches/gb-NNNN.jsonl.gz`: 20,000 UK businesses per file. Filters: operating_status open, confidence >= 0.6, has phone or website, has town, mapped to a listLocal category, deduped on name + postcode.
