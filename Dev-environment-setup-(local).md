# Installation

## Download and install Go

ros-ocp-backend is written in Go. To confirm the current Go version, check the [`go.mod`](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/go.mod) file (currently Go 1.26.x).

```bash
# wget https://go.dev/dl/go1.26.3.linux-amd64.tar.gz
# sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz
# sudo echo "export PATH=$PATH:/usr/local/go/bin"  >> /etc/profile
# source /etc/profile
# go version
```

## Clone the repository

```bash
# git clone https://github.com/RedHatInsights/ros-ocp-backend.git
```

Update /etc/hosts

```text
127.0.0.1       kafka
127.0.0.1       minio
```

Install librdkafka and librdkafka-devel packages

```bash
# dnf install -y librdkafka librdkafka-devel
```

# Usage

## Run dependent services

ros-ocp-backend depends on services like Kafka, Ingress, Kruize, PostgreSQL, and Unleash Edge. Start them with Docker Compose V2 (`docker compose`) before running backend services.

```bash
# cd scripts
# docker compose up
```

Note — If you are unable to pull images from quay.io, try `docker login quay.io` and run `docker compose up` again.

Make targets such as `upload-msg-to-rosocp` already invoke `docker compose` (not the deprecated `docker-compose` CLI).

## Start ROS-OCP-Backend services

Run database migrations first, then start the services needed for your workflow:

```bash
# make db-migrate

# In separate terminals:
# make run-processor              # consumes hccm.ros.events, forwards metrics to Kruize
# make run-recommendation-poller  # consumes rosocp.kruize.recommendations, saves recommendations
# make run-api-server             # serves recommendation APIs on port 8000

# Optional — Housekeeper (no Make targets; run directly):
# go run rosocp.go start housekeeper --sources      # listens on platform.sources.event-stream
# go run rosocp.go start housekeeper --partitions   # one-shot partition cleanup
```

See [Architecture Overview — Housekeeper](Resource-Optimization-For-Openshift:-Architecture-Overview#housekeeper) for what each mode does.

## Unleash (namespace feature flag)

Local `docker compose` includes Unleash Edge on port 3063. Bootstrap config is at `.unleash/bootstrap.json` in the main repo. The `rosocp.namespace_enabled` flag is enabled for org_id `3340851` by default (matching Makefile test identity).

Verify flags:

```bash
# make get_unleash_features
```

To test namespace processing, ensure your test Kafka message uses an org_id enabled in the bootstrap config, or update `.unleash/bootstrap.json` accordingly. Keep `DISABLE_NAMESPACE_RECOMMENDATION` unset/`false`; enabling Unleash for the org is what turns namespace processing on.

## Sending container data

```bash
# make upload-msg-to-rosocp
```

Watch the kafka consumer for a message to arrive:

```bash
# docker compose -f scripts/docker-compose.yml exec kafka kafka-console-consumer --topic=hccm.ros.events --bootstrap-server=localhost:29092
```

Example message:

```
{"request_id": "uuid1234", "b64_identity": "test", "metadata": {"org_id": "3340851", "source_id": "111", "cluster_uuid": "1b36b20f-7fa0-4454-a6d2-008294e06378", "cluster_alias": "name222"}, "files": ["http://localhost:8888/ros-ocp-usage.csv"]}
```

## Sending namespace data

```bash
# make upload-ns-msg-to-rosocp
```

This publishes a Kafka message referencing `scripts/samples/ros_ocp_namespace.csv` (served locally). Namespace CSV files must have `namespace` in the filename for the processor to detect them.

Alternatively, send a custom JSON message via kafka-console-producer:

```bash
# docker compose -f scripts/docker-compose.yml exec kafka kafka-console-producer --topic hccm.ros.events  --broker-list localhost:29092
```

## Get recommendations

After processor and poller have run, fetch recommendations via the API:

```bash
# Container recommendations (default start_date = 1970-01-01)
# make get-recommendations start_date=<YYYY-MM-DD>

# Namespace recommendations
# make get-ns-recommendations start_date=<YYYY-MM-DD>
```

Fetch the OpenAPI spec:

```bash
# make get-openapi
```

# Testing and Linting

ROS-OCP uses golangci-lint for code linting:

```bash
# make lint
```

For running unit tests:

```bash
# make test
```

# Submitting Patches

Patches to fix bugs or add new features are always appreciated. If you are going to work on a specific issue, make sure a GitHub issue or JIRA ticket is open for the change you are going to submit.

1. Create a fork of ros-ocp-backend repo in your GitHub account
2. Create a feature/topic branch

   ```bash
   # git checkout -b <branchName>
   ```

3. Make changes and commit. Reference the issue number via "Refs" or "Fixes" in the commit message.

   ```bash
   # git add <modifiedFile(s)>
   # git commit -m 'Fixes #<bug> - <message>'
   ```

4. Push topic branch to your fork

   ```bash
   # git push origin <branchName>
   ```

5. [Issue a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
