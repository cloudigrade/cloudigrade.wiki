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

# Sources API calls

## Sources calls to create a cloud account
```
SOURCEID=$(http --verify=no --auth $AUTH --body post \
https://ci.cloud.redhat.com/api/sources/v3.0/sources \
name=cloudmeter-demo source_type_id=2 | jq -r .id)
echo $SOURCEID


APPLICATIONID=$(http --verify=no --auth $AUTH --body post \
 https://ci.cloud.redhat.com/api/sources/v3.0/applications \
 application_type_id=5 source_id=$SOURCEID | jq -r .id)
echo $APPLICATIONID

AUTHENTICATIONID=$(http --verify=no --auth $AUTH --body post \
https://ci.cloud.redhat.com/api/sources/v3.0/authentications \
resource_type=Application resource_id=$APPLICATIONID \
password=$ARN \
authtype=cloud-meter-arn | jq -r .id)
echo $AUTHENTICATIONID

APPLICATIONAUTHENTICATIONID=$(http --verify=no --auth $AUTH --body post \
https://ci.cloud.redhat.com/api/sources/v3.0/application_authentications \
application_id=$APPLICATIONID authentication_id=$AUTHENTICATIONID \
| jq -r .id)
echo $APPLICATIONAUTHENTICATIONID
```

## Sources calls to update a cloud account

```
http --verify=no --auth $AUTH --body patch \
https://ci.cloud.redhat.com/api/sources/v3.0/authentications/$AUTHENTICATIONID \
password=$ARN2
```

## Sources calls to delete a cloud account

```
http --verify=no --auth $AUTH --body DELETE \
https://ci.cloud.redhat.com/api/sources/v3.0/sources/$SOURCEID
```

# Kafka topics from sources-api

Each of the above API call to sources will cause sources to fire off messages in a Kafka queue cloudigrade is subscribed to.
cloudigrade reads from the following Kafka topics and relies on sources-api to put appropriate messages on them:

- `ApplicationAuthentication.create`
- `Authentication.update`
- `ApplicationAuthentication.destroy`

clouigrade will only attempt to create a CloudAccount based on messages from `ApplicationAuthentication.create`. cloudigrade must verify that appropriate objects exist in sources-api, and if any of the following conditions is true, the CloudAccount will not be created and the message is effectively ignored:

- Application is not found for application_id for account_number.
- Application type is not "cloudmeter".
- Authentication is not found for authentication_id and account number.
- Authentication authtype is not "cloud-meter-arn".
- Authentication resource_type is not "Application"
- Authentication password is not set. 

Following these sources-api checks, the same verification as with the HTTP API is performed in the user's public cloud account. If that process fails, cloudigrade will not create the CloudAccount and will notify sources-api to update the Application status to "unavailable" with a message describing the cause of failure.

When cloudigrade receives a message from `Authentication.update` for an AWS account, if the message simply updates a new ARN for the same AWS account, cloudigrade will attempt to verify the ARN permissions with AWS and notify sources-api to update the Application status with either "available" or "unavailable" based on the results. If however the message indicates an ARN for a *different* AWS account ID, the original CloudAccount will be delete (include all of its Instances, Runs, etc), and a new CloudAccount will be created. In that latter case, all data tracked from the first CloudAccount is lost.

Messages from the `ApplicationAuthentication.destroy` topics all result in the related CloudAccount being deleted, and all data tracked from the CloudAccount is lost.

# Availability Checks

Sources-monitor will kick off an availability_check on unavailable sources that occurs every ~30 minutes.

This availability_check will send a POST request to the `/availbility_check` cloudmeter endpoint. We tell Sources what this endpoint is with an environment variable CLOUD_METER_AVAILABILITY_CHECK_URL in sources (configured [here](https://github.com/RedHatInsights/e2e-deploy/blob/master/templates/sources/sources-api.yml#L107)).

The expected payload of this check will be {"source_id": "1234"}

When we receive this call, we will identify the clount with the matching source_id and verify the arn.

Two possible things might happen:

1. Unavailable Source is still unavailable. We do nothing
2. Unavailable Source is now available.
    - Mark Clount as enabled.
    - update Authentication and Application (if applicable) availability_status in Sources.
    - If we have not configured cloudtrail for user, do so.
    - If we have not ran initial describe instances, do so.

Cloudigrade also checks to see if available clounts are still available. See [periodic permissions checking](https://github.com/cloudigrade/cloudigrade/wiki/Managing-CloudAccounts#periodic-permissions-checking)

