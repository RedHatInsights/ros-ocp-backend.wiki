# Installation

## Download and install Go
ros-ocp-backend is written in go 1.24.6. To download go run below commands below steps. 

**Note that** the version mentioned may be outdated. The project is currently using a later version. To confirm the current Go version, please check the go.mod file from the project (Refer - https://github.com/RedHatInsights/ros-ocp-backend/blob/main/go.mod).



```bash
# wget https://go.dev/dl/go1.24.6.linux-amd64.tar.gz
# sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.24.6.linux-amd64.tar.gz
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
ros-ocp-backend dependence on few services like Kafka, Ingress, Kruize etc. Before starting ros-ocp-backend we first need to start all other services inside docker container. 

```bash
# cd scripts
# docker-compose up
```
Note - If you are unable to pull image from quay.io then try to login quay.io using `docker login quay.io` and run `docker-compose up` again. 

## Start ROS-OCP-Backend

```bash 
# make db-migrate
# make run-processor
```

## Sending data to local ros-ocp-backend

```bash
# make upload-msg-to-rosocp
```

Watch the kafka consumer for a message to arrive
```bash
# docker-compose exec kafka kafka-console-consumer --topic=platform.upload.rosocp --bootstrap-server=localhost:29092
```
You will see something like this in the consumer terminal.
```
{"request_id": "uuid1234", "b64_identity": "test", "metadata": {"account": "123", "org_id": "345", "source_id": "111", "cluster_id": "222"}, "files": ["http://s3.amazonaws.com/bucket_name/rosocp/ros-usage.csv"]}
```

Instead of using `make upload-msg-to-rosocp` one can send a custom json message to `platform.upload.rosocp` with the help of kafka-console-producer using the below command.

```bash
# docker-compose exec kafka kafka-console-producer --topic platform.upload.rosocp  --broker-list localhost:29092
```
## Get recommendations
To get recommendations after sending data to local ros-ocp-backend use below command.

```bash
# make get-recommendations start_date=<YYYY-MM-DD>
```
else default ``start_date = 1970-01-01`` Epoch date used in UNIX and POSIX systems

# Testing and Linting

ROS-OCP uses golangci-lint for code linting:

```bash
# make lint
```

For running unit tests use below command
```bash
# make test
```

# Submitting Patches
Patches to fix bugs or add new features are always appreciated. If you are going to work on a specific issue, make sure github issue OR JIRA issue ticket is open for the change you are going to submit.
1. Create a fork of ros-ocp-backend repo in your github account
2. Create a feature/topic branch
   
   ```bash
   # git checkout -b <branchName>
   ```
3. Make changes and commit. Please reference the issue number this commit addresses via “Refs” or “Fixes” in the commit message.

   ```bash
   # git add <modifiedFile(s)>
   # git commit -m 'Fixes #<bug> - <message>'
   ```
4. Push topic branch to your fork

   ```bash
   # git push origin <branchName>
   ```
5. [Issue a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
