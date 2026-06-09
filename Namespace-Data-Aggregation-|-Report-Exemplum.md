This documentation describes how **namespace (project-level)** metrics are aggregated in ROS-OCP. For the container pipeline, see [Container Data Aggregation](Data-Aggregation-%7C-Report-Exemplum).

Namespace CSV files are identified when the downloaded filename contains the string `namespace` (see `DetermineCSVType` in the main repo). Sample input: [`scripts/samples/ros_ocp_namespace.csv`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/scripts/samples/ros_ocp_namespace.csv).

## Stage 1 — Raw namespace metrics

When cost-management operator collects namespace-level metrics, the CSV columns differ from container CSVs:

| report_period_start | report_period_end | interval_start | interval_end | namespace | cpu_request_namespace_sum | cpu_limit_namespace_sum | cpu_usage_namespace_avg | cpu_usage_namespace_max | cpu_usage_namespace_min | cpu_throttle_namespace_avg | memory_request_namespace_sum | memory_usage_namespace_avg | memory_rss_usage_namespace_avg | namespace_running_pods_max | namespace_total_pods_avg | … |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Each row represents aggregated metrics for one namespace in one time interval.

## Stage 2 — Creating Dataframe

Same as container path — ROS-OCP loads the CSV into a gota dataframe with namespace-specific column types (`NamespaceCSVColumnMapping` in the main repo).

```
df := dataframe.LoadRecords(data)
```

## Stage 3 — Cleaning Data

Namespace rows are filtered on namespace-level usage columns. Rows with empty or `<none>` namespace values are dropped. Unlike container CSVs, there is **no** filtering on `owner_kind`, `owner_name`, `workload`, or `workload_type` (those columns are absent).

## Stage 4 — Grouping

Namespace metrics are grouped by:

```
dfGroups := df.GroupBy(
    "namespace",
    "interval_start",
    "interval_end",
)
```

There is no k8s object type derivation step (stages 4–5 of the container pipeline do not apply).

## Stage 5 — Data Aggregation

Aggregations are applied per group on namespace-prefixed columns:

| Column | Aggregation |
|--------|-------------|
| `cpu_request_namespace_sum` | SUM |
| `cpu_limit_namespace_sum` | SUM |
| `cpu_usage_namespace_avg` | MEAN |
| `cpu_usage_namespace_max` | MAX |
| `cpu_usage_namespace_min` | MIN |
| `cpu_throttle_namespace_*` | MEAN / MAX / MIN |
| `memory_request_namespace_sum` | SUM |
| `memory_limit_namespace_sum` | SUM |
| `memory_usage_namespace_*` | MEAN / MAX / MIN |
| `memory_rss_usage_namespace_*` | MEAN / MAX / MIN |
| `namespace_running_pods_max` | MAX |
| `namespace_running_pods_avg` | MEAN |
| `namespace_total_pods_max` | MAX |
| `namespace_total_pods_avg` | MEAN |

## Stage 6 — Processor output

After aggregation, the processor:
1. Groups aggregated rows by `namespace` (one experiment per namespace).
2. Creates a Kruize namespace experiment (`experiment_type: namespace`).
3. Creates a `workloads` record with `workload_type = namespace` (nullable container/workload fields).
4. Sends metrics to Kruize via `POST /updateResults`.
5. Publishes a Kafka message to `rosocp.kruize.recommendations` with `experiment_type: namespace`.

The recommendation poller then fetches recommendations and stores them in `namespace_recommendation_sets`.

## Sample Kruize payloads

Example namespace experiment and recommendation JSON payloads are in the main repo under `scripts/samples/`:
* `namespace_create_experiment.json`
* `namespace_update_result.json`
* `namespace_recommendation.json`
