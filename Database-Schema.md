# Database Schema

ROS-OCP uses PostgreSQL. Schema changes are managed via [golang-migrate](https://github.com/golang-migrate/migrate) in the main repo under `migrations/`.

## Entity relationship diagram

Rendered natively on GitHub via [Mermaid](https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/).

```mermaid
erDiagram
    rh_accounts ||--o{ clusters : tenant_id
    clusters ||--o{ workloads : cluster_id
    workloads ||--o{ workload_metrics : workload_id
    workloads ||--o{ recommendation_sets : workload_id
    workloads ||--o{ historical_recommendation_sets : workload_id
    workloads ||--o| namespace_recommendation_sets : workload_id
    workloads ||--o{ historical_namespace_recommendation_sets : workload_id
    rh_accounts {
        bigint id
        string org_id
        string account
    }
    clusters {
        bigint id
        bigint tenant_id
        string source_id
        string cluster_uuid
        string cluster_alias
    }
    workloads {
        bigint id
        string org_id
        bigint cluster_id
        string experiment_name
        string namespace
        string workload_type
    }
    workload_metrics {
        bigint id
        bigint workload_id
        string metric_type
        json usage_metrics
    }
    recommendation_sets {
        uuid id
        bigint workload_id
        string container_name
        json recommendations
    }
    historical_recommendation_sets {
        uuid id
        bigint workload_id
        string container_name
        json recommendations
    }
    namespace_recommendation_sets {
        uuid id
        bigint workload_id
        string org_id
        string namespace_name
        json recommendations
    }
    historical_namespace_recommendation_sets {
        bigint id
        bigint workload_id
        string namespace_name
        json recommendations
    }
```

Key constraints (see table reference below): `rh_accounts.org_id` and `clusters.cluster_uuid` are unique; `namespace_recommendation_sets.workload_id` is unique (one current row per namespace workload).

## Table reference

### Core entities

| Table | Purpose | Key constraints |
|-------|---------|-----------------|
| `rh_accounts` | Insights org/account mapping | `org_id` unique |
| `clusters` | OpenShift cluster registered for an org | `cluster_uuid` unique; `source_id` links to Cost Management / Sources (used by Housekeeper cleanup); FK → `rh_accounts` |
| `workloads` | Kruize experiment per container workload or namespace | unique `(org_id, cluster_id, experiment_name)`; `workload_type` includes `namespace` |
| `workload_metrics` | Time-series usage metrics | partitioned by `org_id`, then by `interval_end` month; `metric_type`: `container` \| `namespace` |

### Current recommendations

| Table | Scope | Uniqueness |
|-------|-------|------------|
| `recommendation_sets` | Container | `(workload_id, container_name)` |
| `namespace_recommendation_sets` | Namespace / project | `workload_id` (one row per namespace workload) |

Both current-recommendation tables store:

| Column group | Columns |
|--------------|---------|
| Current request | `cpu_request_current` NUMERIC(10,4) — cores; `memory_request_current` NUMERIC(20,4) — bytes |
| Sortable variation (×12) | `cpu_variation_{short,medium,long}_{cost,performance}_pct`, `memory_variation_{short,medium,long}_{cost,performance}_pct` — percent of current request; filled by poller |
| Payload | `recommendations` JSONB — full Kruize recommendation terms |
| Monitoring window | `monitoring_start_time`, `monitoring_end_time` |

### Historical recommendations

| Table | Scope | Uniqueness |
|-------|-------|------------|
| `historical_recommendation_sets` | Container | `(workload_id, container_name, monitoring_end_time)` |
| `historical_namespace_recommendation_sets` | Namespace | `(org_id, workload_id, monitoring_end_time)` |

Historical rows store `recommendations` JSONB only (no denormalized sort columns).

## Indexes

| Index | Table | Column(s) |
|-------|-------|-----------|
| `idx_cluster_last_reported_at` | `clusters` | `last_reported_at` |
| `idx_workloads_cluster_id` | `workloads` | `cluster_id` |
| `idx_workloads_containers` | `workloads` | `containers` (GIN) |
| `idx_recommendation_set_workload_id` | `recommendation_sets` | `workload_id` |
| `idx_namespace_recommendation_sets_org_id` | `namespace_recommendation_sets` | `org_id` |
| `idx_namespace_recommendation_sets_workload_id` | `namespace_recommendation_sets` | `workload_id` |

## Migration history (namespace and sorting columns)

| Migration | Description |
|-----------|-------------|
| 000015 | Performance indexes on `clusters.last_reported_at`, `workloads.cluster_id`, `recommendation_sets.workload_id` |
| 000016 | Prepare workloads for namespace: nullable `containers`/`workload_type`/`workload_name`; add `workload_metrics.namespace_name` and `metric_type` enum |
| 000017 | Create `namespace_recommendation_sets` |
| 000018 | Create `historical_namespace_recommendation_sets` |
| 000019 | Add `namespace` value to `sorted_workloadtype` enum |
| 000020–000022 | Namespace variation columns: per-term raw values, then replaced with `*_pct` percent-of-request columns |
| 000021 | Remove legacy aggregate `cpu_variation`/`memory_variation` from namespace tables |
| 000023 | Add same 12 `*_pct` variation columns to `recommendation_sets` (container) |
| 000024 | Add `cpu_request_current` and `memory_request_current` to `recommendation_sets` |
| 000025 | Alter namespace current-request columns to `NUMERIC(10,4)` / `NUMERIC(20,4)` |

## Sortable columns

The recommendation poller computes and stores `cpu_request_current`, `memory_request_current`, and twelve `*_variation_*_pct` columns when saving recommendations. List APIs map `order_by` query parameters to these DB columns. When ordering DESC, NULL values sort last (`NULLS LAST`).

Variation percentages represent **percent change relative to the current request** (same semantics as the API `variation.*.format: "percent"` response fields).

## Historical vs current recommendation tables

* `recommendation_sets` / `namespace_recommendation_sets` — one current recommendation per container (per workload+container) or per namespace workload.
* `historical_recommendation_sets` / `historical_namespace_recommendation_sets` — append-only history keyed by monitoring end time.

How rows are written (New vs Update, upsert keys, sortable columns): [Architecture Overview — How recommendation sets are populated](Resource-Optimization-For-Openshift:-Architecture-Overview#how-recommendation-sets-are-populated).

## Maintainer appendix: dbdiagram.io

For a visual editor with full column detail, paste the [`db-schema`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/docs/database/db-schema) file from the main repo into https://dbdiagram.io/d.

> Prefer this wiki page (Mermaid + tables) as the source of truth. The checked-in `docs/database/db-schema.png` is outdated (pre-namespace / pre-sortable columns); regenerate from `db-schema` via dbdiagram.io if you need a PNG.
