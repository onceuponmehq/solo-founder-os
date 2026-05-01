# Cycle data

Live deltas since the last cycle. Fetched at the start of each briefing.

Structure: one folder per cycle, one file per source bucket. Cycles within a date are referenced by index.

```
cycle/
└── YYYY-MM-DD-cycle-N/
    ├── <bucket-1>.md
    ├── <bucket-2>.md
    └── ...
```

Buckets and their sources are defined by the implementation. See `IMPLEMENTATION.md`.

Add new buckets only when a real recurring source appears.
