This document explains the release process for cloudigrade. cloudigrade relies on [app-interface](https://gitlab.cee.redhat.com/service/app-interface/) to deploy our code to the ephemeral, stage, and prod environments.

Clusters:
- [ephemeral](https://console-openshift-console.apps.c-rh-c-eph.8p0c.p1.openshiftapps.com/k8s/cluster/projects) is used for all ephemeral deployments, such as our pr_checks and local dev work.
- [cloudigrade-stage](https://console-openshift-console.apps.crcs02ue1.urby.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-stage) is our "stage" deployment in the OSDv4 `crcs02ue1` cluster
- [cloudigrade-prod](https://console-openshift-console.apps.crcp01ue1.o9m8.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-prod) is our "prod" deployment in the OSDv4 `crcp01ue1.o9m8.p1` cluster

To kick off a release, simply merge new code into `master`. At that point, a new image will be built and uploaded to Quay, it'll be deployed to stage, and you need to follow the remaining steps below to get it to production.

## How *exactly* do I "promote it to production"?

Before proceeding, you should read [How to work with cloud.redhat.com OSD v4 stage environment](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit), and in particular you should pay attention to the section titled [How to Promote an Image to Stage](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit#bookmark=id.piexggawahhp). The first time you go through this process, you **must** add the ["App SRE bot" devtools-bot](https://gitlab.cee.redhat.com/devtools-bot) user as a "Maintainer" to your forked repo of [app-interface](https://gitlab.cee.redhat.com/service/app-interface/) so that the rest of the automated parts below will work (step 4 below).

1. Merge code you want to release into the master branch.
2. Observe deployment to stage, if we're ready for promotion to production, proceed to next step.
3. In a local fork and branch of [app-interface](https://gitlab.cee.redhat.com/service/app-interface/), update [cloudigrade's deploy-clowder.yml](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/insights/cloudigrade/cicd/deploy-clowder.yml) to set the appropriate `ref` values to the `cloudigrade` commit ref you copied (e.g. `9cbd99a89580ff2134efb8dbc04bdf7b1a9b5dbf`) that you want released in the `cloudigrade-prod` namespace.
4. Push your fork's branch and open a merge request for it.
5. Get another team member to review your change and comment `/lgtm`.
8. After your merge request is accepted, wait for the prod deployment to complete, and verify that the new code is present and functioning.
    - At a minimum, make a request to the `sysconfig` API, and confirm that the version in the response matches the new image hash.

## What is our cadence for updating stage and prod?

Whenever code lands in the `master` branch, it is considered tested and stable, [a build_master job](https://ci.ext.devshift.net/view/cloudigrade/job/cloudigrade-cloudigrade-gh-build-master/) is kicked off that produces an image tagged with the hash of the master branch. Work is actively ongoing to spawn a smoke test after a new stage deployment, that upon succeeding would automatically promote code in stage, to production.

This could mean multiple times a day or maybe not even one a week. It all depends on when new code merges.

## What if there is a problem deploying to stage or production?

Contact [@crc-devprod-team](https://coreos.slack.com/admin/user_groups) in the [#forum-clouddot](https://coreos.slack.com/archives/C022YV4E0NA) channel of the CoreOS Slack.

## What if there is a problem with production?

Please see [Escalation Procedures - cloud.redhat.com](https://docs.google.com/document/d/1cv55VZaxmJp_LkE-SSk54S6IXASnGM05dSonQXiqN9k/edit).
