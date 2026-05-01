# Daily data

Heavy, once-a-day source-of-truth snapshots. Fetched once per day, before the first cycle.

Structure: one folder per day, one file per source bucket.

```
daily/
└── YYYY-MM-DD/
    ├── <bucket-1>.md
    ├── <bucket-2>.md
    └── ...
```

Buckets and their sources are defined by the implementation. See `IMPLEMENTATION.md`.

A bucket file may be missing on a given day (source down, no data). Task generator should handle absence gracefully.
