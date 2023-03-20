# Introduction
The Red Hat Insights resource optimization for OpenShift service enables OpenShift users to monitor their cluster usage and to take action to optimize the usage based on service recommendation.

![](https://github.com/RedHatInsights/ros-ocp-backend/blob/main/docs/images/ROS%20for%20Openshift%20Arch%20Diagram.jpg)

# Workflow
1. Cost management operator runs promql queries and collects container metrics data from the Prometheus server. It creates a tar-archive from the query results
2. Operator uploads created tar-archive to the console.redhat.com with header set to hccm
3. When ingress service receives the archive it uploads it to s3 bucket and sends the request metadata and s3 url of archive to `platform.upload.announce` kafka topic
4. Koku listener (cost-management) application reads the messages from announce topic, downloads the report from s3 bucket and extracts the metric files from the report.
5. Once the data/metrics needed by ros-ocp is extracted from the archive, koku uploads it to another s3 bucket and sends the request metadata and s3 url of metrics file to `hccm.ros.events` kafka topic.
6. ROS-OCP processor consumes messages from `hccm.ros.events` kafka topic and downloads the files from the s3 url mentioned in the message. 
7. ROS-OCP processor parse the downloaded file and aggregates the metrics needed by Kruize application. ros-ocp processor do `POST /createExperiment` to create the experiment in kruize for a particular workload and then does the `POST /updateResults` to forward workload metrics to Kruize service to generate the recommendation for pods request and limits. At the end ros-ocp processor sends the list of created experiment names over the new kafka topic i.e. `rosocp.kruize.experiments`
8. ROS-OCP recommender consumes messages from `rosocp.kruize.experiments` kafka topic and hit the kruize's `/listRecommendations` API and saves received recommendation into ros-ocp DB.
9. ros-ocp-backend also contains an API server which serves the incoming requests from users.


# Cost Management report/archive structure
Cost management operator creates an archive with two types of files: 1st manifest.json and 2nd uuid.csv files.

![](https://github.com/RedHatInsights/ros-ocp-backend/blob/c3ee8d08df86fea61662e3f1a687114478efe477/docs/images/cost%20mgmt%20report.png)

Manifest.json files contain metadata like cluster_id, cr_status, start and end time etc. Full example of manifest.json can be found - [here](https://github.com/patilsuraj767/ros-ocp-backend/blob/convert-to-golang/docs/examples/cost-mgmt%20report/manifest.json)

csv files contain metrics collected from prometheus instance. Example of csv file - [here](https://github.com/patilsuraj767/ros-ocp-backend/tree/convert-to-golang/docs/examples/cost-mgmt%20report)