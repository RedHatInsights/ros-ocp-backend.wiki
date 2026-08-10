# Introduction
The Red Hat Insights resource optimization for OpenShift service enables OpenShift users to monitor their cluster usage and to take action to optimize the usage based on service recommendation.

ROS-OCP supports two recommendation scopes:
* **Container recommendations** — per-container resource optimization for Kubernetes workloads (deployments, daemonsets, etc.).
* **Namespace (project) recommendations** — aggregated resource optimization at the OpenShift project/namespace level.

![ROS for Openshift Arch Diagram](https://github.com/RedHatInsights/ros-ocp-backend/assets/31805557/5d8dce59-750b-4294-bd0c-e2ceb70d2586)

> **Note:** The diagram above shows the main metrics ingest and recommendation path. It does not depict Housekeeper / Sources cleanup (`platform.sources.event-stream`), which runs as a separate background path (see [Housekeeper](#housekeeper) below).

# Workflow
1. Cost management operator runs promql queries and collects **container and namespace** metrics data from the Prometheus server. It creates a tar-archive from the query results.
2. Operator uploads created tar-archive to the console.redhat.com with header set to `hccm`.
3. When ingress service receives the archive it uploads it to s3 bucket and sends the request metadata and s3 url of archive to `platform.upload.announce` kafka topic.
4. Koku listener (cost-management) application reads the messages from announce topic, downloads the report from s3 bucket and extracts the metric files from the report.
5. Once the data/metrics needed by ros-ocp is extracted from the archive, koku uploads it to another s3 bucket and sends the request metadata and s3 url of metrics file(s) to `hccm.ros.events` kafka topic. A single message may reference **multiple CSV files** (container metrics and namespace metrics).
6. ROS-OCP **processor** consumes messages from `hccm.ros.events`, downloads each file, and determines the CSV type from the filename (files whose name contains `namespace` are treated as namespace metrics; all others as container metrics). Namespace files are **skipped** when the `rosocp.namespace_enabled` Unleash flag is disabled for the org, or when `DISABLE_NAMESPACE_RECOMMENDATION` is set in deployment config.
7. ROS-OCP processor parses and aggregates metrics (see [Container Data Aggregation](Data-Aggregation-%7C-Report-Exemplum) and [Namespace Data Aggregation](Namespace-Data-Aggregation-%7C-Report-Exemplum)), then:
   * **Container path:** `POST /createExperiment` + `POST /updateResults` for each container workload experiment (`experiment_type: container`).
   * **Namespace path:** `POST /createExperiment` + `POST /updateResults` for each namespace experiment (`experiment_type: namespace`).
   At the end the processor publishes a message to `rosocp.kruize.recommendations` containing `experiment_name`, `workload_id`, `max_end_timestamp`, and `experiment_type`.
8. **Recommendation-poller** service pulls messages from `rosocp.kruize.recommendations` and calls `POST /updateRecommendation` on Kruize to generate recommendations. It handles both container and namespace experiment types and persists results to `recommendation_sets` or `namespace_recommendation_sets` (see [How recommendation sets are populated](#how-recommendation-sets-are-populated)).
9. **API server** serves recommendation list and detail endpoints to users (see [API Reference](API-Reference)).
10. **Housekeeper** runs outside the ingest path above: Sources cleanup on `platform.sources.event-stream`, and scheduled workload-metrics partition deletion (see [Housekeeper](#housekeeper)).

# How recommendation sets are populated

The recommendation-poller consumes `rosocp.kruize.recommendations` and writes current + historical recommendation rows.

1. Skip if the workload no longer exists (for example after Housekeeper deleted the cluster).
2. Decide **New** vs **Update**:
   * **New** — no current recommendation row for that workload (container) / workload (namespace).
   * **Update** — a current row exists and either the monitoring window advanced by at least `RECOMMENDATION_POLL_INTERVAL_HOURS` (default **24**), or the first-of-month re-recommend rule applies.
3. Call Kruize `POST /updateRecommendation`, then for each valid recommendation:
   * Upsert the **current** row (`recommendation_sets` unique on `(workload_id, container_name)`; `namespace_recommendation_sets` unique on `workload_id`).
   * Insert a matching **historical** row keyed by monitoring end time.
4. At write time the poller also fills sortable columns: `cpu_request_current`, `memory_request_current`, and the twelve `*_variation_*_pct` columns.

See [Database Schema](Database-Schema) for table shapes.

# Housekeeper

Housekeeper is a separate process (`./rosocp start housekeeper …`) with two mutually exclusive modes defined in [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml):

| Mode | Deployment | Command | Purpose |
|------|------------|---------|---------|
| Sources listener | `housekeeper` deployment | `start housekeeper --sources` | Clean up when a Cost Management application is destroyed in Sources |
| Partition cleaner | CronJob `delete-rosocp-partitions` | `start housekeeper --partitions` | Drop old `workload_metrics` partitions |

## Sources cleanup (`platform.sources.event-stream`)

The Sources listener consumes Kafka topic **`platform.sources.event-stream`** (config: `SOURCES_EVENT_TOPIC`).

When a message has header `event_type=Application.destroy` and the payload’s `application_type_id` matches the Cost Management application:

1. Look up `clusters` by `source_id`.
2. For each workload on that cluster, delete the Kruize experiment.
3. Delete the cluster row. Related workloads, metrics, and recommendation rows cascade via foreign keys.

This path is independent of `hccm.ros.events` / `rosocp.kruize.recommendations`.

## Partition cleanup

The partition job calls `drop_ros_partition(…)` using `DATA_RETENTION_PERIOD` (default **15** days). Schedule is `PARTITION_DELETE_INTERVAL` in clowdapp. Details: [Deployment configuration](Deployment-configuration).

# Feature Flags and Configuration

Deployment defaults live in [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml). Values can be overridden per environment (ephemeral via bonfire; stage/prod via the Insights platform deployment configuration) without code changes. See [Deployment configuration](Deployment-configuration) for the full parameter reference and override workflow.

## Unleash feature flag
`rosocp.namespace_enabled` — controls whether namespace CSV files are processed and namespace APIs return data.
* Uses `org_id` for controlled rollout.
* Stage UI — https://insights-stage.unleash.devshift.net/
* Prod UI — https://insights.unleash.devshift.net/

Access to stage/prod Unleash UI requires appropriate internal roles. For local development, Unleash Edge runs via `docker compose` with bootstrap config at `.unleash/bootstrap.json` (see [Dev environment setup](Dev-environment-setup-(local))).

## Deployment parameters (summary)
* `DISABLE_NAMESPACE_RECOMMENDATION` — when `true`, disables namespace experiment processing at the deployment level (hard kill switch). This is **not** a substitute for Unleash: leave it `false` (the default) and enable `rosocp.namespace_enabled` for the org when testing namespace recommendations.
* `UPDATE_KRUIZE_PERF_PROFILE` — when `true`, the processor may update Kruize's performance profile to the expected version on startup.

Both are overridden per environment alongside other clowdapp parameters. Details: [Deployment configuration](Deployment-configuration).

# Cost Management report/archive structure
Cost management operator creates an archive with two types of files: manifest.json and uuid.csv files.

![](https://github.com/RedHatInsights/ros-ocp-backend/blob/c3ee8d08df86fea61662e3f1a687114478efe477/docs/images/cost%20mgmt%20report.png)

Manifest.json files contain metadata like cluster_id, cr_status, start and end time etc. Full example of manifest.json can be found — [here](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/docs/examples/cost-mgmt%20report/manifest.json).

CSV files contain metrics collected from prometheus. There are two formats:
* **Container CSV** — per-container columns (`cpu_usage_container_*`, etc.). Example in [cost-mgmt.tar.gz](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/docs/examples/cost-mgmt%20report/cost-mgmt.tar.gz) and `scripts/samples/ros-ocp-usage.csv`.
* **Namespace CSV** — per-namespace columns (`cpu_usage_namespace_*`, `namespace_running_pods_*`, etc.). Example: `scripts/samples/ros_ocp_namespace.csv`. Koku forwards these with a filename containing `namespace`.

# Database
Recommendation data is stored in PostgreSQL. See [Database Schema](Database-Schema) for table definitions, indexes, and migration history (migrations 000016–000025 added namespace tables and sortable columns for both container and namespace recommendation sets).

# API endpoints
| Scope | List | Detail |
|-------|------|--------|
| Container | `GET /recommendations/openshift` | `GET /recommendations/openshift/{recommendation-id}` |
| Namespace (project) | `GET /recommendations/openshift/namespace` | `GET /recommendations/openshift/namespace/{recommendation-id}` |

Full parameter and response documentation: [API Reference](API-Reference) and the authoritative [openapi.json](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/openapi.json) in the main repository.

# Related documentation
* [Container Data Aggregation](Data-Aggregation-%7C-Report-Exemplum)
* [Namespace Data Aggregation](Namespace-Data-Aggregation-%7C-Report-Exemplum)
* [Database Schema](Database-Schema)
* [API Reference](API-Reference)
* [Deployment configuration](Deployment-configuration)
* [Dev environment setup (local)](Dev-environment-setup-(local))
* [Deploying in ephemeral environment](Deploying-in-ephemeral-environment)
* [Kruize API Schema](https://github.com/kruize/autotune/blob/mvp_demo/design/MonitoringModeAPI.md)
