# Project Validation Notes

- Synthetic CSV records: **171**
- Dataset time window: **2026-11-18 09:00–15:00**
- SPL detection files: **15**
- Dashboard XML files: **4**
- Saved searches: **15** (disabled by default)

The CSV is generated as a compact training dataset. Before treating a detection as validated, ingest the data into your Splunk Enterprise instance, confirm timestamp parsing and field extraction, run each SPL search, inspect raw events, and document actual result counts and dispositions. The repository intentionally does not claim measured precision, recall, or false-positive rates because those metrics require a defined labeled dataset and evaluation process.
