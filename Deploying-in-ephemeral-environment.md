Before deploying ros-ocp-backend to ephemeral environment make sure you check [Getting Started with Ephemeral Environments (EE)](https://consoledot.pages.redhat.com/docs/dev/creating-a-new-app/using-ee/getting-started-with-ees.html) document to get access to the ephemeral openshift cluster and also go through [Installing and using bonfire](https://consoledot.pages.redhat.com/docs/dev/creating-a-new-app/using-ee/bonfire.html) document.

Once you have installed bonfire cli tool and fetched the openshift login token using [Installing and using bonfire](https://consoledot.pages.redhat.com/docs/dev/creating-a-new-app/using-ee/bonfire.html) document you can follow along with this document.

For how `clowdapp.yaml` parameters are defined and overridden (ephemeral, stage, and production), see [Deployment configuration](Deployment-configuration).

# Usage

Use the below bonfire command to deploy ros-ocp-backend in EE.

```bash
# bonfire deploy ros -C kruize -C ros-ocp-backend
```

- `-C` flag is for specific component(s) that should be processed.

Running the above command will reserve a namespace for you in the EE cluster and will deploy ros-ocp-backend and its dependent services (ingress, kafka, kruize, etc.) in the reserved namespace.

At the end of above command execution it will print the name of reserved namespace. This namespace is by default reserved for an hour but reservation can be extended using:

```bash
# bonfire namespace extend -d 2h <NAMESPACE>
```

- `-d` flag is for the duration.

View all the deployed services:

```bash
# oc get pods -n <NAMESPACE>
```

## Upload container metrics

To upload a container CSV metrics file to the deployed instance:

```bash
# make archive-to-minio env=<env_name>
```

This uploads the default sample file (`scripts/samples/ros-ocp-usage.csv`) to minio and pushes a message on `hccm.ros.events`.

For a custom CSV file:

```bash
# make archive-to-minio env=<env_name> CSVfile=</location/of/csvfile>
```

## Upload namespace metrics

Use a namespace CSV file whose filename contains `namespace` (e.g. `scripts/samples/ros_ocp_namespace.csv`):

```bash
# make archive-to-minio env=<env_name> CSVfile=./scripts/samples/ros_ocp_namespace.csv
```

Namespace processing requires the `rosocp.namespace_enabled` Unleash flag for your test org. Leave `DISABLE_NAMESPACE_RECOMMENDATION` at `'False'` (the default); that parameter is a hard kill switch, not an alternative to Unleash.

## Get recommendations

Container recommendations:

```bash
# make get-recommendations env=<env_name> start_date=<YYYY-MM-DD>
```

Namespace recommendations:

```bash
# make get-ns-recommendations env=<env_name> start_date=<YYYY-MM-DD>
```

See [API Reference](API-Reference) for query parameters and response formats.

# Custom bonfire config

Bonfire is one way to override `clowdapp.yaml` defaults for ephemeral deployments. See [Deployment configuration](Deployment-configuration) for other commonly overridden parameters (for example `UPDATE_KRUIZE_PERF_PROFILE`).

If you want to use custom images, custom parameters, or a locally modified `clowdapp.yaml` while deploying ros-ocp-backend, modify `~/.config/bonfire/config.yaml` as below:

```
# Bonfire deployment configuration
apps:
- name: ros-ocp-backend
  components:
    - name: ros-ocp-backend-test
      host: local
      repo: ~/redhat-projects/ros-ocp-backend
      path: /clowdapp.yaml
      parameters:
        RBAC_ENABLE: 'False'
        DISABLE_NAMESPACE_RECOMMENDATION: 'False'
        UPDATE_KRUIZE_PERF_PROFILE: 'true'
        IMAGE_TAG: 5458e0b
        IMAGE: quay.io/cloudservices/ros-ocp-backend
    - name: kruize-test
      host: local
      repo: ~/redhat-projects/ros-ocp-backend
      path: /kruize-clowdapp.yaml
      parameters:
        KRUIZE_IMAGE: quay.io/cloudservices/autotune
        KRUIZE_IMAGE_TAG: 6c23945
        KRUIZE_LOGGING_LEVEL: debug
```

Deploy using the config file:

```bash
# bonfire deploy ros-ocp-backend
```
