# listlocal-data

Prepared listing batches for listlocaldirectory.co.uk, loaded by the `import-listings-batch` edge function.

- Source: Overture Maps Foundation, Places theme, release 2026-11-18.0 (https://overturemaps.org). Licence: CDLA-Permissive-2.0 (some records ODbL via OpenStreetMap). Attribution: © Overture Maps Foundation, © OpenStreetMap contributors.
- `batches/gb-NNNN.jsonl.gz`: 20,000 UK businesses per file. Filters: operating_status open, confidence >= 0.6, has phone or website, has town, mapped to a listLocal category, deduped on name + postcode.
- `batches/ca-NNNN.jsonl.gz` (ca-0001..0025, 497,348 rows): Canada. Overture 2026-11-18.0, not marked closed, confidence >= 0.8, valid province + postcode (A1A 1A1), valid 10-digit phone, real website (social/booking/directory pages go to the leads file instead), deduped on name+postcode and phone+postcode, kiosks/ATMs/lockers/booths dropped. Rows with an email first (273K), then rows where the drip must find the email on the website. Shuffled so the same domain or name is at least 200 rows apart. Location "Town, PROV".
