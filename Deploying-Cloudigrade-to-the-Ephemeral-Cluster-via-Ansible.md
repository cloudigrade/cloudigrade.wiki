Hey! Looking to do this manually? Check [this out](https://github.com/cloudigrade/cloudigrade/wiki/Deploying-Cloudigrade-to-the-Ephemeral-Cluster).

## Index

- [Initial Setup](#initial-setup)
  - [AppSRE Requirements](#appsre-requirements)
  - [Ephemeral Cluster](#ephemeral-cluster)
  - [Dependency Requirements](#dependency-requirements)
- [Interacting with the Ephemeral Cluster](#interacting-with-the-ephemeral-cluster)
  - [Reserving a Namespace](#reserving-a-namespace)
  - [Extending the Namespace Reservation Time](#extending-the-namespace-reservation-time)
  - [Releasing a Namespace](#releasing-a-namespace)
  - [Populating Cloudigrade with Sample Data and Querying It](#populating-cloudigrade-with-sample-data-and-querying-it)
- [Deploying Cloudigrade - Latest](#deploying-cloudigrade-latest)
- [Deploying Cloudigrade - Local Code](#deploying-cloudigrade-local-code)
- [Cleanup Cloudigrade Deployment](#cleanup-cloudigrade-deployment)

## Initial Setup
### AppSRE Requirements

Before using the Ephemeral cluster, your AppSre user account needs to have the 
ephemeral-users role added and include a GPG key.

Check that your `/data/teams/insights/users/<redhat_user_id>.yml` in
https://gitlab.cee.redhat.com/service/app-interface has both:

```
roles:
- $ ref: /teams/insights/roles/ephemeral-users.yml

public_gpg_key: |
  mQIN....
```

If not, an MR needs to be created against gitlab.cee.redhat.com/service/app-interface/.

References:
- https://clouddot.pages.redhat.com/docs/dev/getting-started/ephemeral/onboarding.html
- https://gitlab.cee.redhat.com/service/app-interface#generating-a-gpg-key

GPG key for app-sre needs to be generated. 

```
$ brew install gpg
$ gpg --full-generate-key
```

- Select (1) RSA and RSA
- keysize 4096
- (0) Key does not expire and confirm
- Real name: <Your_Full_Name>
- Email address: <your_redhat_id>@redhat.com
- Comment: (skip)
- Confirm and select (O) for Okay
- Enter passphrase twice

To list the GPG keys
```
$ gpg --list-secret-keys --keyid-format LONG
```

To export the key, only the liens between the ------ delimiters and not including
the last line starting with =, i.e. =8D0v
```
$ gpg --armor --export <your_redhat_user_id>@redhat.com   
```

Then the request for the app-interface API credentials via the file:
`/data/app-interface/requests/<your_redhat_user_id>-app-interface-production-basic-auth.yaml`

```
---
$schema: /app-interface/credentials-request-1.yml

labels: {}

name: <your_redhat_user_id>-app-interface-production-basic-auth

description: |
  I would like to be able to use qontract commands locally to query app-interface.
  This will be used for deploying test environments on the c-rh-c-eph cluster.

user:
  $ref: /teams/insights/users/<your_redhat_user_id>.yml

credentials: app-interface-production-dev-access
```

See sample MR here:
https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/20618/diffs

If creating the MR from a fork, make sure to add @devtools-bot as Maintainer to your fork.

After the MR is merged, you will receive an E-mail from App SRE with the encrypted
credentials for the Ephemeral cluster. Save the credentials received (-----BEGIN PGP …
to END PGP MESSAGE--------) to a file and decode via gpg -d <file>,
that will prompt for the gpg passphrase from earlier and display the
credentials like:

```
app-interface-prod-dev-access:<your_password>
```

Save the above in the file `~/.config/bonfire/env` as follows replacing
<your_password> on the APP_INTERFACE_PASSWORD line with what was just received:

```
APP_INTERFACE_BASE_URL="app-interface.apps.appsrep05ue1.zqxk.p1.openshiftapps.com"
APP_INTERFACE_BASE_URL_REQUIRES_AUTH="app-interface.devshift.net"
APP_INTERFACE_USERNAME=app-interface-prod-dev-access
APP_INTERFACE_PASSWORD=<your_password>
```

[Back to Index](#Index)

___
### Ephemeral Cluster

The Ephemeral cluster is located here:

```angular2html
https://console-openshift-console.apps.c-rh-c-eph.8p0c.p1.openshiftapps.com/
```

For accessing the Ephemeral cluster, first request an OC token:

- Go to: https://oauth-openshift.apps.c-rh-c-eph.8p0c.p1.openshiftapps.com/oauth/token/request
- Login via your Github account
- Allow access
- Display Token
- Save token as ${OC_API_TOKEN}

Then you can login to the Ephemeral cluster as follows:

```
$ oc login --token=${OC_API_TOKEN} --server=https://api.c-rh-c-eph.8p0c.p1.openshiftapps.com:6443
```

The token does expire periodically at which point you would need to repeat the above process.

[Back to Index](#Index)

___
### Dependency Requirements

The instructions here are intended to be run from the cloudigrade directory where poetry python environment is installed.

```
$ cd cloudigrade_repo
$ poetry install
$ poetry shell
```

[Back to Index](#Index)

___
## Interacting with the Ephemeral Cluster

Since the cluster is only ephemeral in name, and the available namespaces quite limited, we ask that developers consciously reserve and release namespaces as their needs require.

### Reserving a Namespace

By default, namespaces are reserved for one hour. However, for development or testing 
purposes that may not be sufficient. In the following example, we'll grab an
ephemeral namespace for 8 hours.

```
$ NAMESPACE=$(bonfire namespace reserve --duration 8)
$ oc project ${NAMESPACE}
```

Here above, the NAMESPACE environment variable reflects the Ephemeral cluster
namespace/project we will be using, i.e. `ephemeral-17`.  We'll reference that 
environment variable in the examples that follow.

[Back to Index](#Index)

___
## Extending the Namespace reservation time

If your remaining namespace reservation time is almost finished and you still
need to do additional work, you can extend your reservation as follows:

First, check to see how much time left you have, that is shown in the EXPIRES IN column:

```
$ cd ~/deploy
$ bonfire namespace list --mine
```

```
NAME          RESERVED    READY    REQUESTER    EXPIRES IN
------------  ----------  -------  -----------  ------------
ephemeral-17  true        false    abellotti    1h10m13s
```

You can extend your reservation to let's say another 4 hours as follows:

```
$ bonfire namespace reserve --duration 4 ${NAMESPACE}
```

After a short while you'll see the new expiration time:

```
$ bonfire namespace list --mine
```

```
NAME          RESERVED    READY    REQUESTER    EXPIRES IN
------------  ----------  -------  -----------  ------------
ephemeral-17  true        false    abellotti    3h59m50s
```

[Back to Index](#Index)

___
## Releasing a Namespace

After completing the needed development or testing, the namespace can be 
released as follows so it can be used by other folks:

```
$ cd ~/deploy
$ bonfire namespace release ${NAMESPACE}
```

[Back to Index](#Index)

___
## Populating Cloudigrade with Sample Data and Querying it

First thing to do is to get the Cloudigrade API Pod:

```
$ oc get pods
```

```
NAME                                                        READY   STATUS      RESTARTS   AGE
cloudigrade-api-c5b7c47dc-2gzmt                             1/1     Running     0          3h8m
cloudigrade-api-c5b7c47dc-kwr9n                             1/1     Running     0          3h11m
cloudigrade-beat-555d5d7887-mdwzg                           1/1     Running     1          3h11m
cloudigrade-db-7b6d6cdc5f-r2mc9                             1/1     Running     1          3h11m
cloudigrade-listener-c568b4b45-fld47                        1/1     Running     1          3h11m
cloudigrade-worker-6dfcb9bf98-k592d                         1/1     Running     1          3h11m
cloudigrade-worker-6dfcb9bf98-zpn6g                         1/1     Running     0          3h9m
...
```

Let's pick the first Running cloudigrade-api pod `cloudigrade-api-c5b7c47dc-2gzmt`

We can create a test user and then create some random data:

```
$ oc rsh pods/cloudigrade-api-c5b7c47dc-2gzmt python3 manage.py \
    createsuperuser --username "1234567" --noinput --email "test_user@redhat.com"
$ oc rsh pods/cloudigrade-api-c5b7c47dc-2gzmt python3 manage.py \
    spawndata --confirm --rhel_chance 1 --instance_count 500 "1" "Wed July 14"
```

Next we would want to port forward 8000 to that Cloudigrade API Pod:

```
$ oc port-forward pods/cloudigrade-api-c5b7c47dc-2gzmt  8000:8000 &
```

We can then access the API as follows:

```
$ my_identity=$(echo '{
  "identity": {
    "account_number": "1234567",
    "user": {
      "is_org_admin": true
    }
  } 
}' | base64)
$ http "localhost:8000/api/cloudigrade/v2/instances/" "X-RH-IDENTITY:${my_identity}" | jq -C
```

[Back to Index](#Index)

___
## Deploying Cloudigrade (Latest)

In this example, we will deploy the latest cloudigrade image from the
quay.io/cloudservices repo:

Deploy cloudigrade by issuing the following command, below is the minimum needed to deploy cloudigrade. 

```
ansible-playbook \
  -e namespace=${NAMESPACE} \
  -e env=${CLOUDIGRADE_ENVIRONMENT} \
  -e aws_access_key_id=${AWS_ACCESS_KEY_ID} \
  -e aws_secret_access_key=${AWS_SECRET_ACCESS_KEY} \
    deployment/playbooks/manage-clowder.yml
```

Deploying cloudigrade to an ephemeral namespace will also deploy its database,
postigrade, sources, kafka and rbac (a dependency of sources). The following lists
the deployed components:

- cloudigrade
  * cloudigrade-api
  * cloudigrade-beat
  * cloudigrade-listener
  * cloudigrade-worker
  * cloudigrade-db (PostGreSQL v12)
- postigrade
  * postigrade-svc
- sources
  * sources-api-svc
  * sources-api-redis
  * sources-api-sidekiq
  * sources-api-db
- sources-monitor
- sources-superkey-worker
- kafka
- rbac
  
After a successful deployment of cloudigrade and its dependencies, you will notice 
quite a few pods running. Here's an example of what you may see:

```
$ oc get pods
```

```
NAME                                                        READY   STATUS      RESTARTS   AGE
cloudigrade-api-6ff5594497-gkm5m                            1/1     Running     0          47m
cloudigrade-api-6ff5594497-xljjs                            1/1     Running     0          44m
cloudigrade-beat-75bc5cf5cc-k988p                           1/1     Running     3          47m
cloudigrade-db-9c4d98757-f49bk                              1/1     Running     1          47m
cloudigrade-listener-5c7cd454d7-nf585                       1/1     Running     1          47m
cloudigrade-worker-694c75fd9b-7wnnh                         1/1     Running     0          47m
cloudigrade-worker-694c75fd9b-l7c8g                         1/1     Running     0          46m
env-ephemeral-17-aa6cc032-connect-5c9dd6f6c4-dsmtt          1/1     Running     0          176m
env-ephemeral-17-aa6cc032-entity-operator-7cc8fbcf9-97v6d   3/3     Running     0          176m
env-ephemeral-17-aa6cc032-kafka-0                           1/1     Running     0          176m
env-ephemeral-17-aa6cc032-zookeeper-0                       1/1     Running     0          177m
env-ephemeral-17-featureflags-6688b8d6f7-jvw7s              1/1     Running     2          177m
env-ephemeral-17-minio-64bbf75b96-d6nqn                     1/1     Running     0          176m
featureflags-db-559b99b675-wnh6w                            1/1     Running     1          176m
postigrade-svc-6b78bfbbb5-nmskc                             1/1     Running     1          47m
prometheus-operator-5cfb5694f5-tpk8d                        1/1     Running     0          177m
rbac-db-8665555c6c-mrwgp                                    1/1     Running     1          47m
rbac-redis-76d5885494-ppmkn                                 1/1     Running     0          47m
rbac-service-55df6c44f5-9cctr                               1/1     Running     0          47m
rbac-service-55df6c44f5-g7s6k                               1/1     Running     0          45m
sources-api-db-67ffcc5cbd-2fl59                             1/1     Running     1          47m
sources-api-redis-5b64746954-nmnwh                          1/1     Running     0          47m
sources-api-sidekiq-7b7f66b9b5-sh9l2                        1/1     Running     2          47m
sources-api-svc-5bcd868cc-tb595                             1/1     Running     0          47m
sources-monitor-available-sources-1627585200-h45gb          0/1     Completed   0          13m
sources-monitor-unavailable-sources-1627584300-7zm9d        0/1     Completed   0          28m
sources-superkey-worker-svc-64b84dbd69-l2n7k                1/1     Running     0          47m
```

[Back to Index](#Index)

___
## Deploying Cloudigrade (Local Code)

For development purposes, it is useful to be able to build and deploy local copies
of cloudigrade and postigrade to the Ephemeral cluster.

- Note your project directories, we will use the `~/projects/cloudigrade` and `~/projects/postigrade` directories for
this example.
- We will build and push the projects to your account on quay.io, referenced 
here below as ${QUAY_USER}
  * cloudigrade image: quay.io/${QUAY_USER}/cloudigrade
  * postigrade image: quay.io/${QUAY_USER}/postigrade

First docker login to your quay.io account as ${QUAY_USER}

```
$ docker login quay.io
```

You next need to add your pull secret to the Ephemeral namespace and include it
in the ClowdEnvironment for that namespace so Clowder can pull the images
from your repo. Fortunately, this playbook will do the hard part of applying it for you, all you'll need to do is pull down the secret file and have the path to it ready.

- Login to your quay.io account 
- Using the username button at the top right, navigate to _Account Settings_
- Click on _CLI Password: Generate Encrypted Password_ and Enter your password
- Click on _Kubernetes Secret_
- View and save your ${QUAY_USER}-secret.yml file locally.

Deploy cloudigrade and postigrade using the developer images and new image tags:

```
ansible-playbook \
        -e push_local_state=present \
        -e pull_secret_path="~/Downloads/${QUAY_USER}-secret.yml" \
        -e quay_user=${QUAY_USER} \
        -e namespace=${NAMESPACE} \
        -e env=${CLOUDIGRADE_ENVIRONMENT} \
        -e aws_access_key_id=${AWS_ACCESS_KEY_ID} \
        -e aws_secret_access_key=${AWS_SECRET_ACCESS_KEY} \
        -e cloudigrade_deployment_host=local \
        -e cloudigrade_deployment_repo="~/projects/cloudigrade" \
        -e postigrade_deployment_host=local \
        -e postigrade_deployment_repo="~/projects/postigrade" \
                deployment/playbooks/manage-clowder.yml
```

The playbook will build and push your images based on the state of your repo, setup the pull secret, and deploy cloudigrade/postigrade.

With the above instructions, please keep in mind to periodically prune older
tagged images locally and on quay.io.

[Back to Index](#Index)

___
## Cleanup Cloudigrade Deployment

```
ansible-playbook \
  -e clowder_state=absent \
  -e namespace=${NAMESPACE} \
    deployment/playbooks/manage-clowder.yml
```

Once Cloudigrade is cleaned up, you will see only the following pods in the
namespace:

```
$ oc get pods
```

```
NAME                                                        READY   STATUS    RESTARTS   AGE
env-ephemeral-17-aa6cc032-connect-5c9dd6f6c4-dsmtt          1/1     Running   0          179m
env-ephemeral-17-aa6cc032-entity-operator-7cc8fbcf9-97v6d   3/3     Running   0          179m
env-ephemeral-17-aa6cc032-kafka-0                           1/1     Running   0          3h
env-ephemeral-17-aa6cc032-zookeeper-0                       1/1     Running   0          3h
env-ephemeral-17-featureflags-6688b8d6f7-jvw7s              1/1     Running   2          3h
env-ephemeral-17-minio-64bbf75b96-d6nqn                     1/1     Running   0          179m
featureflags-db-559b99b675-wnh6w                            1/1     Running   1          179m
prometheus-operator-5cfb5694f5-tpk8d                        1/1     Running   0          3h1m
```

After which, you can re-deploy Cloudigrade in the same namespace for further
development or testing.

[Back to Index](#Index)

___
