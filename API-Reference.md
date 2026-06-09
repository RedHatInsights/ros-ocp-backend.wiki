# API Reference

Authoritative OpenAPI specification: [`openapi.json`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/openapi.json) in the main repository.

Base path (via gateway): `/api/cost-management/v1`

## Container recommendations

### List — `GET /recommendations/openshift`

Returns paginated container workload recommendations.

**Response formats:** JSON (default) or CSV (`Accept: text/csv` or `format=csv`). CSV export is limited to 1000 records.

**Common query parameters:**

| Parameter | Description |
|-----------|-------------|
| `start_date`, `end_date` | Filter by monitoring period (`YYYY-MM-DD`) |
| `offset`, `limit` | Pagination |
| `order_by`, `order_how` | Sort field and direction (`ASC` / `DESC`, default DESC) |
| `cpu-unit` | `cores` (default) or `millicores` |
| `memory-unit` | `bytes` (default), `MiB`, or `GiB` |
| `true-units` | Return values in real-world units |

**Filter parameters** (partial match unless noted):

| Parameter | Notes |
|-----------|-------|
| `cluster` | Partial match on alias; exact match on UUID |
| `exclude[cluster]` | Exclude by alias or UUID |
| `filter[exact:cluster]` | Exact match on alias or UUID |
| `workload_type` | Exact match: daemonset, deployment, deploymentconfig, replicaset, replicationcontroller, statefulset |
| `exclude[workload_type]`, `filter[exact:workload_type]` | Exclude / exact variants |
| `workload` | Partial match on workload name |
| `exclude[workload]`, `filter[exact:workload]` | Exclude / exact variants |
| `container` | Partial match on container name |
| `exclude[container]`, `filter[exact:container]` | Exclude / exact variants |
| `project` | Partial match on namespace/project name |
| `exclude[project]`, `filter[exact:project]` | Exclude / exact variants |

**`order_by` values:** `cluster`, `workload_type`, `workload`, `project`, `container`, `last_reported`, `cpu_request_current`, `memory_request_current`, and twelve variation fields (`cpu_variation_short_cost`, `cpu_variation_short_performance`, … `memory_variation_long_performance`). Variation values are **percent of current request**.

### Detail — `GET /recommendations/openshift/{recommendation-id}`

Returns a single container recommendation by UUID.

## Namespace (project) recommendations

Namespace APIs require the `rosocp.namespace_enabled` Unleash flag for the org. This feature is in limited preview.

### List — `GET /recommendations/openshift/namespace`

Returns paginated namespace/project recommendations.

**Response format:** JSON only (CSV returns HTTP 406).

**Filter parameters:**

| Parameter | Notes |
|-----------|-------|
| `cluster`, `exclude[cluster]`, `filter[exact:cluster]` | Same semantics as container list |
| `project` | Partial match on project/namespace name |
| `exclude[project]`, `filter[exact:project]` | Exclude / exact variants |
| `start_date`, `end_date` | Date range filter |

**`order_by` values:** `cluster`, `project`, `last_reported`, `cpu_request_current`, `memory_request_current`, and the same twelve variation fields as container list.

RBAC scopes namespace list/detail access to the **project** resource type.

### Detail — `GET /recommendations/openshift/namespace/{recommendation-id}`

Returns a single namespace recommendation by UUID.

## Variation response format

Recommendation payloads include a `variation` object per term (short/medium/long) and engine (cost/performance). Variation amounts are expressed as **percent of the current request**, with `"format": "percent"`. This aligns with the pre-computed `*_pct` DB columns used for sorting.

Example (abbreviated):

```json
"variation": {
  "requests": {
    "cpu": { "amount": 22.0, "format": "percent" },
    "memory": { "amount": 45.0, "format": "percent" }
  }
}
```

## OpenAPI discovery

When running the API locally:

```bash
make get-openapi
```

Or fetch: `GET /api/cost-management/v1/recommendations/openshift/openapi.json`

## Local testing

```bash
# Container recommendations
make get-recommendations start_date=1970-01-01

# Namespace recommendations
make get-ns-recommendations start_date=1970-01-01
```

See [Dev environment setup (local)](Dev-environment-setup-(local)) for the full end-to-end flow.
