# ci-cache-report

> Find the cache that has been missing on every run since March.

**Status:** 🚧 In development

## Overview

Report cache hit rate and restore time per workflow and key prefix, so a cache that has been missing for months becomes visible.

## Features

- Classifies hit, partial hit and miss from the cache step output in job logs
- Aggregates by workflow, job and key prefix rather than one number for the whole repo
- Reports restore and save duration, so a slow hit is caught as well as an outright miss
- Trend view over time that pins down the week a key prefix stopped hitting
- Lists live cache entries and repository cache quota use via the Actions cache API
- Terminal table plus CSV and JSON for tracking the number release over release

## Stack

Go + go-github (Actions cache and logs APIs), cobra, olekukonko/tablewriter.

## Usage

```bash
ci-cache-report --repo owner/example --since 30d --group-by key-prefix --format table
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [gha-cache-optimizer](https://github.com/moveeeax/gha-cache-optimizer/issues/1).
