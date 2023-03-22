Before deploying ros-ocp-backend to ephemeral environment make sure you check [Getting Started with Ephemeral Environments (EE)](https://consoledot.pages.redhat.com/docs/dev/getting-started/ephemeral/getting-started-with-ees.html) document to get access to the ephemeral openshift cluster and also go through [Installing and using bonfire](https://consoledot.pages.redhat.com/docs/dev/getting-started/ephemeral/install-bonfire.html) document. 

Once you have installed bonfire cli tool and fetched the openshift login token using [Installing and using bonfire](https://consoledot.pages.redhat.com/docs/dev/getting-started/ephemeral/install-bonfire.html) document you can follow along with this document. 


# Usage

Use the below bonfire command to deploy ros-ocp-backend in EE.

```bash
# bonfire deploy ros -C ros-ocp-backend
```
- -C flag is for specific component(s) that should processed.

Running the above command will a reserve namespace for you in the EE cluster and will deploy the ros-ocp-backend and its dependent service(ingress, kafka, kruize, etc) in the reserved namespace.

At the end of above command execution it will print the name of reserved namespace, this namespace is by default reserved for an hour but reservation can be extend using below command. 

```bash
# bonfire namespace extend -d 2h <NAMESPACE>
```
- -d flag is for the duration.

View all the deployed services

```bash
# oc get pods -n <NAMESPACE>
```

# Custom bonfire config 

If you want to use the custom images or custom parameters or want to use the locally create/modified clowdapp.yaml file while deploying ros-ocp-backend then you need to modify `~/.config/bonfire/config.yaml` file as below

```
# Bonfire deployment configuration
apps:
- name: ros-ocp-backend
  components:
    - name: ros-ocp-backend-test
      host: local
      repo: ~/redhat-projects/ros-ocp-backend/
      path: /clowdapp.yaml
      parameters:
        IMAGE_TAG: test
        IMAGE: quay.io/supatil/ros-ocp-backend
        KRUIZE_IMAGE: quay.io/supatil/autotune_operator
        KRUIZE_IMAGE_TAG: test2

```
And use the below bonfire command to deploy the app in the EE which would be using the `.config` file for its configuration.

```bash
# bonfire deploy ros-ocp-backend
```