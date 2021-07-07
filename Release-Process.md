This document explains the release process for cloudigrade. cloudigrade relies on [e2e-deploy](https://github.com/RedHatInsights/e2e-deploy/), [saas-templates](https://gitlab.cee.redhat.com/insights-platform/saas-templates/-/tree/master/templates/cloudigrade), and [app-interface](https://gitlab.cee.redhat.com/service/app-interface/) to deploy our code to the ci, qa, stage, and prod environments.

See also this walkthrough and demo of this process on 2020-09-08: https://bluejeans.com/s/Y2HBlEAC8Vz

**IMPORTANT NOTE**: There are *two* OpenShift Dedicated versions, *three* clusters, and *four* projects where our services currently run:
- [cloudigrade-ci](https://console.insights-dev.openshift.com/console/project/cloudigrade-ci/overview) is our "ci" deployment in the OSDv3 `insights-dev` cluster
- [cloudigrade-qa](https://console.insights-dev.openshift.com/console/project/cloudigrade-qa/overview) is our "qa" deployment in the OSDv3 `insights-dev` cluster
- [cloudigrade-stage](https://console-openshift-console.apps.crcs02ue1.urby.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-stage) is our "stage" deployment in the OSDv4 `crcs02ue1` cluster
- [cloudigrade-prod](https://console-openshift-console.apps.crcp01ue1.o9m8.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-prod) is our "prod" deployment in the OSDv4 `crcp01ue1.o9m8.p1` cluster

Our CI and QA releases are driven by the [deploy job in Jenkins](https://jenkins-jenkins.5a9f.insights-dev.openshiftapps.com/job/ops/job/deployCloudigrade/). To kick off a release to ci and qa, simply merge new code into `master`. At that point, a new image should have been built and uploaded to Quay, and you need to follow the remaining steps below to get it to stage and production.

## How *exactly* do I "promote it to production"?

Before proceeding, you should read [How to work with cloud.redhat.com OSD v4 stage environment](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit), and in particular you should pay attention to the section titled [How to Promote an Image to Stage](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit#bookmark=id.piexggawahhp). The first time you go through this process, you **must** add the ["App SRE bot" devtools-bot](https://gitlab.cee.redhat.com/devtools-bot) user as a "Maintainer" to your forked repo of [app-interface](https://gitlab.cee.redhat.com/service/app-interface/) so that the rest of the automated parts below will work (step 5 below).

1. [Create a tag/release](https://github.com/cloudigrade/cloudigrade/releases) using [semantic versioning](https://semver.org/) (e.g. `0.3.1`), and watch the [GitHub tag workflow](https://github.com/cloudigrade/cloudigrade/actions/workflows/tag.yml) that will run when the tag is created.
2. Verify that a new image tag with the same git tag now exists in Quay.  See [Quay's cloudigrade repo](https://quay.io/repository/cloudservices/cloudigrade?tab=tags).
3. Verify that any recent changes in [e2e-deploy](https://github.com/RedHatInsights/e2e-deploy/) for cloudigrade have migrated to [saas-templates](https://gitlab.cee.redhat.com/insights-platform/saas-templates/-/tree/master/templates/cloudigrade).
   - There is an automated process to update `saas-templates` whenever there is a change to `e2e-deploy`. Manually verify that your changes have been found and committed to `saas-templates` by the `App-SRE Team` user. If those changes haven't been migrated within 15 minutes of the `e2e-deploy` merge, ask in the [Ansible #forum-clouddot](https://ansible.slack.com/archives/CA0SL3420) or [CoreOS #sd-app-sre](https://coreos.slack.com/archives/CCRND57FW) channels why it isn't running.
4. Get a recent commit ref for a commit in `saas-templates` that includes your changes.
5. In a local fork and branch of [app-interface](https://gitlab.cee.redhat.com/service/app-interface/), update [cloudigrade's deploy.yml](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/insights/cloudigrade/deploy.yml) to set:
   - the appropriate `IMAGE_REF` values to the Quay image tag value you copied (e.g. `0.3.1`).
   - the appropriate `ref` values to the `saas-templates` commit ref you copied (e.g. `9cbd99a89580ff2134efb8dbc04bdf7b1a9b5dbf`).
   - **IMPORTANT NOTE**: This should first be performed *only* for values in the `stage-cloudigrade-stage` namespaces.
6. Push your fork's branch and open a merge request for it.
7. Get another team member to review your change and comment `/lgtm`.
8. After your merge request is accepted, wait for the stage deployment to complete, and verify that the new code is present and functioning.
    - At a minimum, make a request to the `sysconfig` API, and confirm that the version in the response matches the new git and image tag.
9. Repeat steps 5-8 to update values in the `cloudigrade-prod` namespaces.

## What is our cadence for updating stage and prod?

Whenever we have new code in the `master` branch and are reasonably confident that it's stable, we deploy to stage and prod. "Reasonably confident" is of course subjective, but we strive to only merge to `master` when code is complete and stable. If we anticipate any behavior changes with the APIs, please check with the QE folks _before_ deploying so that they may have the opportunity to run integration tests.

This could mean multiple times a day or maybe not even one a week. It all depends on when new code is ready.

## What if there is a problem deploying to stage or production?

Contact [@crc-devprod-team](https://coreos.slack.com/admin/user_groups) in the [#forum-clouddot](https://coreos.slack.com/archives/C022YV4E0NA/p1625671525490600) channel of the CoreOS Slack.

## What if there is a problem with production?

Please see [Escalation Procedures - cloud.redhat.com](https://docs.google.com/document/d/1cv55VZaxmJp_LkE-SSk54S6IXASnGM05dSonQXiqN9k/edit).

## Future Release/Deployment Process

On 2020-07-08 and 2020-07-09, the team met to discuss and choose ways to improve our release process. You can find recordings and notes from those discussions here:

- [Improving Deployments (2020 edition)](https://bluejeans.com/s/uhaAE)
- [Improving Deployments (2020 edition), Part 2](https://bluejeans.com/s/MAjgp)
- [MAKE DEPLOYMENTS GREAT AGAIN Or: How I Learned to Stop Worrying and Love the Tag](https://docs.google.com/document/d/1YAtaJ8H5N922WD0u2XldbGtnB1E25K__TQMsr9uQHBA/edit?usp=sharing)

The key problems we had identified that we wanted to address includes:

- QE needs to be able to ***test* code at a specific point in time**, knowing that no new changes have been introduced since testing started.
- QE needs to be able to ***deploy* tested code at a specific point in time**, knowing that no new changes have been introduced since testing started.
- We don't have a **clear process to promote and deploy hotfixes** in isolation without potentially including other changes.
- We cannot easily **see what is currently deployed** to production.
- We cannot easily **know what was deployed** to production at any past time.
- **Deployment schedule** is improvised and inconsistent.
- Deployments do not happen **frequently**.
- Deployments depend on someone **manually running a Jenkins build**.
- Need a way to **(re)deploy a *previous* version** in case of a critically bad release.

The best solution we chose requires us to **tag specific versions of cloudigrade** instead of simply promoting master's latest commit. We will start using [git tags](https://gitlab.com/cloudigrade/cloudigrade/-/tags) again, and we likely need to change the way we interact with e2e-deploy to make it use those tags.