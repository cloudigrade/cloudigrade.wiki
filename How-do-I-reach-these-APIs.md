# Where do I go for X?

| version | environment   | url                                                | required auth header           | required extra headers                           | optional extra headers |
| ------- | ------------- | -------------------------------------------------- | ------------------------------ | ------------------------------------------------ | ---------------------- |
| v2      | production    | https://cloud.redhat.com/api/cloudigrade/v2/       | `Authorization: Basic AbCdXyZ` |
| v2      | stage         | https://cloud.stage.redhat.com/api/cloudigrade/v2/ | `Authorization: Basic AbCdXyZ` |
| v2      | qa            | https://qa.cloud.redhat.com/api/cloudigrade/v2/    | `Authorization: Basic AbCdXyZ` |
| v2      | ci            | https://ci.cloud.redhat.com/api/cloudigrade/v2/    | `Authorization: Basic AbCdXyZ` |
| v2      | review branch | http://review.ci.cloudigra.de/api/cloudigrade/v2/    | `X-RH-IDENTITY` | `X-4Scale-Branch:branch-name` | `X-4Scale-Debug:1`     |


# How do I auth?

For most environments, [HTTP Basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) which is handled upstream by the [Insights 3scale server](https://docs.google.com/spreadsheets/d/1occFQZoDQitFti0l276OqeA6MwYwP8Dmx_I97UsZqMQ/). In production, use real credentials for your Red Hat customer account. In qa and ci environments, use any valid `@redhat.com` email address with the secret shared password (ask a team member if you don't have it) or use the special `insights-qa` user.

Review environments do not sit behind 3scale and therefore do not accept basic auth. Instead, you must simulate 3scale's custom `X-RH-IDENTITY` request header. See the examples section below for reference.

## httpie examples

**Important note**: qa, ci, and review environments are only accessible on Red Hat's local internal network or via Red Hat's VPN. Stage sits behind a squid proxy. Only the prod environment is publicly accessible.

prod:

```bash
http --auth $REDHAT_USERNAME:$REDHAT_PASSWORD \
    https://cloud.redhat.com/api/cloudigrade/v2/sysconfig/
```

stage:

```bash
http --auth $REDHAT_USERNAME:$REDHAT_PASSWORD \
 --proxy="https:http://squid.corp.redhat.com:3128" \
 https://cloud.stage.redhat.com/api/cloudigrade/v2/sysconfig/

```

qa:

```bash
http --verify=false --auth $REDHAT_USERNAME:$REDHAT_PASSWORD \
    https://qa.cloud.redhat.com/api/cloudigrade/v2/sysconfig/
```

ci:

```bash
http --verify=false --auth $REDHAT_USERNAME:$REDHAT_PASSWORD \
    https://ci.cloud.redhat.com/api/cloudigrade/v2/sysconfig/
```

review:

```bash
export HTTP_X_RH_IDENTITY=$(echo '{"identity":{"account_number":"6089719","user":{"is_org_admin":true}}}' | base64)
http --verify=false review.ci.cloudigra.de/api/cloudigrade/v2/accounts/ \
    "X-RH-IDENTITY:${HTTP_X_RH_IDENTITY}" X-4Scale-Branch:420-example
```

# How do I create "sources"?

cloudigrade v2 relies on the Insights platform to have created sources to feed into cloudigrade's cloud account creation and deletion. To create a source in the Insights UI, try the following pages:

- production:
  - https://cloud.redhat.com/settings/sources
  - https://cloud.redhat.com/beta/settings/sources
- stage:
  - https://cloud.stage.redhat.com/settings/sources
- qa:
  - https://qa.cloud.redhat.com/settings/sources
  - https://qa.cloud.redhat.com/beta/settings/sources
- ci and review:
  - https://ci.cloud.redhat.com/settings/sources
  - https://ci.cloud.redhat.com/beta/settings/sources

Alternatively, you may interact directly with `sources-api` if you have also access to it. For a recent demonstration of that interaction, see https://asciinema.org/a/313796 (starting around 00:14).

# What is that "review" environment?

When developers push new branches to GitLab, a job runs to build a short-lived environment to review the changes in that branch. When the branch is deleted, the environment is also deleted. For implementation details, please see the `Deploy Review` and `Clean Up Review` jobs in [`.gitlab-ci.yml`](https://gitlab.com/cloudigrade/cloudigrade/-/blob/master/.gitlab-ci.yml)

Note that review environments and the main CI deployment all share the same configuration values for communicating with sources-api and Kafka. If developers want to interact with those parts of the platform, they must coordinate with the team (preferably over Slack) to temporarily scale down the listener and Celery beat pods for any other review or CI cloudigrade deployments so there is no contention for those shared resources.

# Internal APIs

Cloudigrade has a set of internal APIs used by the devs for debugging, and potentially in the future also used by Tally for retrieving a list of all available cloud accounts. 

| environment   | url                                           | required extras |
| ------- | ------------- | -------------------------------------------------- | 
| production    | https://internal.cloud.redhat.com/api/cloudigrade/internal/    | cert-auth not available see: https://issues.redhat.com/browse/RHCLOUD-12091 |
| stage-cert | http://mtls.internal.cloud.stage.redhat.com/api/cloudigrade/internal/ | Use the `https:http://squid.corp.redhat.com:3128` squid proxy |
| stage         | https://internal.cloud.stage.redhat.com/api/cloudigrade/internal/ | Use the `https:http://squid.corp.redhat.com:3128` squid proxy |
| qa            | N/A   | |
| ci            | https://ci.internal.cloud.redhat.com/api/cloudigrade/internal/   | cert-auth not available |


All of the internal urls are mapped from `/internal/` -> `/api/cloudigrade/internal/`, this means that our internal APIs live at `/api/cloudigrade/internal/api/cloudigrade/v1/`.

Authentication and Authorization to these APIs uses [turnpike](https://internal.cloud.redhat.com/docs/services/turnpike/). Because there is no turnpike in the QA environment, our internal APIs are only available for CI, Stage, and Prod. Authorization is dependent on the user having the `doppler-dev` role. 

To add a user to this role, use [rover](https://rover.redhat.com/groups/group/doppler-dev) for the production environment, and [rover in stage](https://rover.stage.redhat.com/groups/group/doppler-dev) for the CI and Stage environments.

While the root url at `https://internal.cloud.redhat.com/api/cloudigrade/internal/api/cloudigrade/v1/` requires a valid identity header and user to access, the specific views (e.g. `/api/cloudigrade/internal/api/cloudigrade/v1/users/`, `/api/cloudigrade/internal/api/cloudigrade/v1/accounts/`, etc.) only requires the user have the required Rover role. 

Turnpike is configured to check for this role [here](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/insights/turnpike/deploy.yml#L223).

Currently, we have no way to access the non mtls APIs strictly from command-line tools. The Turnpike team suggests accessing an API first from a browser to get a valid SSO session, copying the `session` cookie from the browser, and including that cookie in subsequent command-line requests.

To access the mtls API (only available in stage for now), use the certs that were shared via Google Drive. 

## httpie examples for internal APIs

prod:

```bash
PROD_SESSION="your-prod-session-cookie-value-here"
http \
    https://internal.cloud.redhat.com/api/cloudigrade/internal/api/cloudigrade/v1/users/ \
    "Cookie:session=${PROD_SESSION}"
```

stage:

```bash
STAGE_SESSION="your-stage-session-cookie-value-here"
http \
    --proxy="https:http://squid.corp.redhat.com:3128" \
    https://internal.cloud.stage.redhat.com/api/cloudigrade/internal/api/cloudigrade/v1/users/ \
    "Cookie:session=${STAGE_SESSION}"
```


stage with cert-auth:

```bash
http \
    --proxy="https:http://squid.corp.redhat.com:3128" \
    --cert=cloudigrade-turnpike.crt --cert-key=cloudigrade-turnpike.key \
    https://mtls.internal.cloud.stage.redhat.com/api/cloudigrade/internal/api/cloudigrade/v1/users/
```

ci:

```bash
CI_SESSION="your-ci-session-cookie-value-here"
http --verify=false \
    https://ci.internal.cloud.redhat.com/api/cloudigrade/internal/api/cloudigrade/v1/cloudaccounts/ \
    "Cookie:session=$CI_SESSION"
```



