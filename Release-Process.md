This document explains the release process for cloudigrade. cloudigrade relies on [e2e-deploy](https://github.com/RedHatInsights/e2e-deploy/) to deploy its code to ci, qa, stage, and production.

See also this walkthrough and demo of this process on 2020-09-08: https://bluejeans.com/s/Y2HBlEAC8Vz

**IMPORTANT NOTE**: There are *two* OpenShift Dedicated versions, *three* clusters, and *four* projects where our services currently run:
- OSDv3
  - cluster `insights-dev`
    - [OSDv3 insights-dev cloudigrade-ci](https://console.insights-dev.openshift.com/console/project/cloudigrade-ci/overview)
    - [OSDv3 insights-dev cloudigrade-qa](https://console.insights-dev.openshift.com/console/project/cloudigrade-qa/overview)
- OSDv4
  - cluster `crcs02ue1` ("stage" as of 2020-12-14)
    - [OSDv4 crcs02ue1 cloudigrade-stage](https://console-openshift-console.apps.crcs02ue1.urby.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-stage)
  - cluster `crcp01ue1.o9m8.p1` ("prod")
    - [OSDv4 crcp01ue1 cloudigrade-prod](https://console-openshift-console.apps.crcp01ue1.o9m8.p1.openshiftapps.com/k8s/cluster/projects/cloudigrade-prod)

Our CI and QA releases are driven by the [deploy job in Jenkins](https://jenkins-jenkins.5a9f.insights-dev.openshiftapps.com/job/ops/job/deployCloudigrade/). To kick off a release to ci and qa, simply merge new code into master. At that point, a new image should have been built and uploaded to Quay, and you need to follow the remaining steps below to get it to stage and production.

## But how *exactly* do I "promote it to production" for OSDv4?

Before proceeding, you should read [How to work with cloud.redhat.com OSD v4 stage environment](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit), and in particular you should  pay attention to the section titled [How to Promote an Image to Stage](https://docs.google.com/document/d/1RSdVkeNT-ab1EGGDBJt1BIIVQVJ7NMsTZodTzDOm720/edit#bookmark=id.piexggawahhp). 
  - **NOTE** The first time you go through this process, you'll need to add the `InsightsDroid` to your forked repo of `app-interface` so that the rest of the automated parts below will work (step 4 below).

1. Complete the steps to promote for OSDv3. This should have resulted in new images and tags pushed to Quay.
2. Verify that the new image has been built, tagged, and pushed to Quay. See [Quay's cloudigrade repo](https://quay.io/repository/cloudservices/cloudigrade?tab=tags).
3. Get the abbreviated seven-character image tag from Quay. (e.g. `1dd9278`)
4. Verify that any recent changes in e2e-deploy for cloudigrade have migrated to [saas-templates](https://gitlab.cee.redhat.com/insights-platform/saas-templates/-/tree/master/templates/cloudigrade).
  - **IMPORTANT NOTE**: There is an automated process to update [saas-templates](https://gitlab.cee.redhat.com/insights-platform/saas-templates/) whenever there is a change to [e2e-deploy](https://github.com/RedHatInsights/e2e-deploy/). As of 2020-09-08, this appears to be running and making commits by the `InsightsDroid` user. Please manually verify that your change has been picked up and made by `InsightsDroid`. If those changes haven't been made by `InsightsDroid`, you will need to manually apply changes and open a merge request.
5. Get a recent commit ref for a commit in `saas-templates` that includes your changes.
6. In a local fork and branch of [app-interface](https://gitlab.cee.redhat.com/service/app-interface/), update [cloudigrade's deploy.yml](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/insights/cloudigrade/deploy.yml) to set:
  - the appropriate `IMAGE_REF` values to the Quay image tag value you copied (e.g. `825e2a6`).
  - the appropriate `ref` values to the `saas-templates` commit ref you copied (e.g. `9cbd99a89580ff2134efb8dbc04bdf7b1a9b5dbf`).
7. Push your fork's branch and open a merge request for it.
8. Get another team member to review your change and comment `/lgtm`.

## What is our cadence for verifying stage before going to production?

Whenever we have new code in `master` branch and are reasonably confident that it's stable, we deploy to stage and prod. "Reasonably confident" is of course subjective, but we strive to only merge to `master` when code is complete and stable. If we anticipate any behavior changes with the APIs, please check with the QE folks _before_ deploying so that they may have the opportunity to run integration tests.

This could mean multiple times a day or maybe not even one a week. It all depends on when new code is ready.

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