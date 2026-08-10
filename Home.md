# ros-ocp-backend

**ros-ocp-backend** is the backend service for [Resource Optimization for OpenShift](https://www.redhat.com/en/blog/red-hat-insights-brings-resource-optimization-red-hat-openshift) on Red Hat Insights. It ingests OpenShift usage metrics from Cost Management, forwards them to [Kruize](https://github.com/kruize/autotune) for analysis, stores recommendations in PostgreSQL, and exposes REST APIs for the Insights UI and customers.

Source code: [RedHatInsights/ros-ocp-backend](https://github.com/RedHatInsights/ros-ocp-backend)

## What it does

OpenShift clusters report container and namespace resource usage through the Cost Management operator. ros-ocp-backend:

1. Consumes metric CSV files from Kafka (`hccm.ros.events`).
2. Aggregates and normalizes the data for Kruize experiments.
3. Polls Kruize for CPU and memory recommendations (short, medium, and long term; cost and performance engines).
4. Serves recommendations via the Cost Management API gateway.

Customers use these recommendations to right-size workload requests and limits.

## Recommendation scopes

| Scope | Description | API prefix |
|-------|-------------|------------|
| **Container** | Per-container optimization for deployments, daemonsets, statefulsets, and similar workload types | `/recommendations/openshift` |
| **Namespace (project)** | Aggregated optimization at the OpenShift project level (limited preview; gated by Unleash) | `/recommendations/openshift/namespace` |

## Service components

The backend runs as several processes (see `clowdapp.yaml` in the main repo):

| Component | Role |
|-----------|------|
| **Processor** | Ingests metrics, creates Kruize experiments, publishes to `rosocp.kruize.recommendations` |
| **Recommendation poller** | Fetches recommendations from Kruize and writes to the database |
| **API server** | List/detail endpoints, filtering, sorting, JSON and CSV export |
| **Housekeeper** | Sources cleanup (`platform.sources.event-stream`) and workload-metrics partition maintenance |

![Architecture overview](https://github.com/RedHatInsights/ros-ocp-backend/assets/31805557/5d8dce59-750b-4294-bd0c-e2ceb70d2586)

> The diagram shows the main ingest path. Housekeeper / Sources cleanup is documented in the [Architecture Overview](Resource-Optimization-For-Openshift:-Architecture-Overview#housekeeper).

For the full data-flow walkthrough, see [Architecture Overview](Resource-Optimization-For-Openshift:-Architecture-Overview).

## Documentation

### Architecture and data flow
* [Resource Optimization For Openshift: Architecture Overview](Resource-Optimization-For-Openshift:-Architecture-Overview)
* [Container Data Aggregation | Report Exemplum](Data-Aggregation-%7C-Report-Exemplum)
* [Namespace Data Aggregation | Report Exemplum](Namespace-Data-Aggregation-%7C-Report-Exemplum)

### Reference
* [Database Schema](Database-Schema)
* [API Reference](API-Reference)
* [Kruize API Schema](https://github.com/kruize/autotune/blob/mvp_demo/design/MonitoringModeAPI.md)
* [OpenAPI spec](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/openapi.json) (in main repo)

### Developing and deploying
* [Deployment configuration](Deployment-configuration)
* [Dev environment setup (local)](Dev-environment-setup-(local))
* [Deploying in ephemeral environment](Deploying-in-ephemeral-environment)

### Further reading
* [Red Hat Insights Brings Resource Optimization to Red Hat OpenShift](https://www.redhat.com/en/blog/red-hat-insights-brings-resource-optimization-red-hat-openshift) (product blog)
