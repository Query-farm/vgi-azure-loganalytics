<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-azure-loganalytics</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-azure-loganalytics/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-azure-loganalytics/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-azure-loganalytics/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-azure-loganalytics?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/azure-loganalytics/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-azure-loganalytics</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (**Azure Monitor Log Analytics**) for DuckDB. KQL passthrough to an Azure Monitor / Log Analytics workspace as one DuckDB table function, `loganalytics_query(kql, workspace)`. The KQL text is sent verbatim and each Kusto result row comes back as one JSON `result` string. A plain call pulls a `timespan` window (an ISO-8601 duration, default `P1D`); for incremental pulls, project `TimeGenerated` in the KQL and pass `since := '<prior _watermark_next>'`, and the function adds a marker row (`_row_kind = 'marker'`) whose `_watermark_next` is the cursor to persist. Very large result sets (over roughly 500k rows / 64 MB) must be time-sliced by the caller. A credential-free `loganalytics_tables` view lists queryable tables with sample KQL.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/azure-loganalytics/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'azure' AS azure (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-azure-loganalytics'
);

-- Bind loganalytics_query and expose its result columns (credential-free;
-- drop LIMIT 0 and attach an azure_graph secret to run the KQL against a
-- real workspace)
SELECT result, _row_kind, _watermark_next
FROM azure.main.loganalytics_query(
  'AzureActivity | take 1',
  '00000000-0000-0000-0000-000000000000'
)
LIMIT 0;

-- Snapshot: the 100 most recent audit-log entries over the last day
SELECT result
FROM azure.main.loganalytics_query(
  'AuditLogs | take 100',
  '<workspace-guid>'
)
WHERE _row_kind IS NULL;

-- Last-day ingested GB per table from the Usage table, joined to
-- loganalytics_tables for each table's category (NULL for tables outside
-- the curated index), largest first
SELECT u.result->>'DataType' AS table_name, t.category,
  CAST(u.result->>'IngestedGB' AS DOUBLE) AS ingested_gb
FROM azure.main.loganalytics_query(
  'Usage | summarize IngestedGB = sum(Quantity) / 1000 by DataType',
  '<workspace-guid>'
) u
LEFT JOIN azure.main.loganalytics_tables t
  ON t.table_name = u.result->>'DataType'
WHERE u._row_kind IS NULL
ORDER BY ingested_gb DESC, table_name;
```

## Documentation

- **[Orchard: vgi-azure-loganalytics](https://query.farm/products/orchard/connectors/azure-loganalytics/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/azure-loganalytics/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
