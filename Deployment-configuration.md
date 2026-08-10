# Deployment configuration

ros-ocp-backend is deployed on OpenShift via a ClowdApp template in [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml). That file defines:

- Deployments (processor, recommendation-poller, api, housekeeper)
- Default **parameters** (image, replicas, resource limits, feature env vars)
- How parameters map to container **environment variables**

## Default vs overridden values

| Context | How parameters are set |
|---------|-------------------------|
| **Repo defaults** | `parameters:` section at the bottom of [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml) |
| **Ephemeral / local** | Bonfire `~/.config/bonfire/config.yaml` — override `parameters` for your component (see [Deploying in ephemeral environment](Deploying-in-ephemeral-environment)) |
| **Stage / production** | Environment-specific values applied by the Insights platform deployment configuration, overriding `clowdapp.yaml` defaults without application code changes |

Feature rollouts are often controlled through a combination of deployment parameter overrides and Unleash feature flags. Examples include enabling namespace recommendation processing and turning on Kruize performance profile updates in selected environments before broader production rollout.

Changes to stage and production overrides follow the Insights platform's standard deployment review process. Contact the ros-ocp team or platform operators for environment-specific values.

## Commonly overridden parameters

These parameters appear in `clowdapp.yaml` and are frequently tuned per environment:

| Parameter | Default | Pods | Purpose |
|-----------|---------|------|---------|
| `DISABLE_NAMESPACE_RECOMMENDATION` | `false` | processor, recommendation-poller | When `true`, namespace experiment processing is disabled at deployment level (hard kill switch). Not a substitute for Unleash — enable `rosocp.namespace_enabled` for the org to process namespace data. |
| `UPDATE_KRUIZE_PERF_PROFILE` | `false` | processor | When `true`, the processor may update Kruize's performance profile if the running version is older than the target (see `KRUIZE_PERFORMANCE_PROFILE_VERSION` in application config). |
| `IMAGE` / `IMAGE_TAG` | quay image + build tag | all | Pin a specific container image for testing or rollback |
| `RBAC_ENABLE` | `true` | api | Enable or disable RBAC checks on API requests (often set to `False` in ephemeral) |
| `LOG_LEVEL` | `INFO` | processor, api, housekeeper | Log verbosity for most components |
| `RECOMMENDATION_POLLER_LOG_LEVEL` | `INFO` | recommendation-poller | Log verbosity for the poller |
| `KRUIZE_WAIT_TIME` | `120` | processor, recommendation-poller | Seconds to wait before calling Kruize recommendation APIs |
| `KRUIZE_HOST` / `KRUIZE_PORT` | `kruize-recommendations` / `10000` | processor, poller, housekeeper | Kruize service endpoint |
| `PROCESSOR_REPLICA_COUNT` / `POLLER_REPLICA_COUNT` / `API_REPLICA_COUNT` | `1` | respective deployments | Horizontal scale per component |
| `CPU_REQUEST_ROSOCP` / `MEMORY_REQUEST_ROSOCP` / `CPU_LIMIT_ROSOCP` / `MEMORY_LIMIT_ROSOCP` | see clowdapp | all | Container resource requests and limits |
| `PARTITION_DELETE_INTERVAL` | cron schedule | housekeeper job | Schedule for workload-metrics partition cleanup |

The full parameter list with descriptions is in the `parameters:` block of [`clowdapp.yaml`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/clowdapp.yaml).

## Example: ephemeral overrides via bonfire

When deploying locally or to an ephemeral environment, override parameters in `~/.config/bonfire/config.yaml`:

```
parameters:
  RBAC_ENABLE: 'False'
  DISABLE_NAMESPACE_RECOMMENDATION: 'False'
  UPDATE_KRUIZE_PERF_PROFILE: 'true'
  IMAGE_TAG: <your-tag>
```

See [Deploying in ephemeral environment](Deploying-in-ephemeral-environment) for the full bonfire configuration example.

## Related configuration

### Unleash feature flags

Org-scoped flags control gradual rollout independent of clowdapp parameters. The primary flag for namespace functionality is `rosocp.namespace_enabled` (uses `org_id` for stickiness).

- Stage UI — https://insights-stage.unleash.devshift.net/
- Prod UI — https://insights.unleash.devshift.net/

Access to stage/prod Unleash UI requires appropriate internal roles. For local development, Unleash Edge runs via `docker compose` with bootstrap config at `.unleash/bootstrap.json` (see [Dev environment setup](Dev-environment-setup-(local))).

See [Architecture Overview](Resource-Optimization-For-Openshift:-Architecture-Overview) for how flags and deployment parameters interact.

### Application config (environment variables)

Additional runtime settings are loaded from environment variables in [`internal/config/config.go`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/internal/config/config.go). When `CLOWDER_ENABLED=True`, Clowder injects Kafka, database, and related connection settings automatically.

Notable settings not always exposed as clowdapp parameters include:

| Variable | Default (non-Clowder) | Purpose |
|----------|----------------------|---------|
| `KRUIZE_PERFORMANCE_PROFILE_VERSION` | `v2.0` | Target performance profile version when `UPDATE_KRUIZE_PERF_PROFILE` is enabled |
| `KRUIZE_MAX_BULK_CHUNK_SIZE` | `100` | Max metrics rows per Kruize bulk update |
| `DATA_RETENTION_PERIOD` | `15` | Data retention in days |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` | clowdapp (api only) | API database connection pool sizing |

## Related documentation

* [Architecture Overview](Resource-Optimization-For-Openshift:-Architecture-Overview)
* [Deploying in ephemeral environment](Deploying-in-ephemeral-environment)
* [Dev environment setup (local)](Dev-environment-setup-(local))
