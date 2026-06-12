# Introduction
The Red Hat Insights resource optimization for OpenShift service enables OpenShift users to monitor their cluster usage and to take action to optimize the usage based on service recommendation.

ROS-OCP supports two recommendation scopes:
* **Container recommendations** — per-container resource optimization for Kubernetes workloads (deployments, daemonsets, etc.).
* **Namespace (project) recommendations** — aggregated resource optimization at the OpenShift project/namespace level.

![ROS for Openshift Arch Diagram](https://github.com/RedHatInsights/ros-ocp-backend/assets/31805557/5d8dce59-750b-4294-bd0c-e2ceb70d2586)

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
8. **Recommendation-poller** service pulls messages from `rosocp.kruize.recommendations` and calls `POST /updateRecommendation` on Kruize to generate recommendations. It handles both container and namespace experiment types and persists results to `recommendation_sets` or `namespace_recommendation_sets` respectively. The poller also pre-computes sortable columns (`cpu_request_current`, `memory_request_current`, and per-term variation percentage columns) at insert time.
9. **API server** serves recommendation list and detail endpoints to users (see [API Reference](API-Reference)).
10. **Housekeeper** service runs background maintenance: Sources integration cleanup and workload-metrics partition management.

# Feature Flags and Configuration

Deployment defaults live in [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml). Values can be overridden per environment (ephemeral via bonfire; stage/prod via the Insights platform deployment configuration) without code changes. See [Deployment configuration](Deployment-configuration) for the full parameter reference and override workflow.

## Unleash feature flag
`rosocp.namespace_enabled` — controls whether namespace CSV files are processed and namespace APIs return data.
* Uses `org_id` for controlled rollout.
* Stage UI — https://insights-stage.unleash.devshift.net/
* Prod UI — https://insights.unleash.devshift.net/

Access to stage/prod Unleash UI requires appropriate internal roles. For local development, Unleash Edge runs via `docker-compose` with bootstrap config at `.unleash/bootstrap.json` (see [Dev environment setup](Dev-environment-setup-(local))).

## Deployment parameters (summary)
* `DISABLE_NAMESPACE_RECOMMENDATION` — when `true`, the recommendation poller skips namespace experiment processing even if metrics were ingested.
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
