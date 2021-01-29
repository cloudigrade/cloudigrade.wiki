# Managing CloudAccounts

Or: What are the ways a user can create, update, and delete CloudAccounts?

In the context of cloudigrade, a CloudAccount is the parent object that relates to a user's account a public cloud (such as AWS). The CloudAccount has Instances, InstanceEvents, and other relevant data coming from the user's public cloud account.

A user can have many CloudAccount objects if they have many separate accounts in the various public clouds, but there can exist at most only one CloudAccount object for one public cloud account. One user cannot have multiple CloudAccounts for one actual public cloud account, and multiple user cannot have their own CloudAccounts for a "shared" public cloud account. In the case of multiple users sharing a public cloud account, only the first user with verified access to the public cloud account may have its CloudAccount.

## CRUD for CloudAccounts

There are two mechanisms for creating and manging CloudAccounts within cloudigrade: the synchronous HTTP API and the asynchronous Kafka message topics that receive messages from sources-api.

### HTTP API

The HTTP API is described in detail with examples in [REST API Example Usage](https://gitlab.com/cloudigrade/cloudigrade/-/blob/master/docs/rest-api-examples.rst), but the general actions around CloudAccounts can be summarized as follows, with access scoped to objects belonging to the authenticated user:

- `HTTP POST /api/v2/accounts/` creates and returns a new CloudAccount
- `HTTP GET /api/v2/accounts/` gets a list of all CloudAccounts
- `HTTP GET /api/v2/accounts/{id}/` gets the CloudAccount with id `{id}`
- `HTTP PATCH /api/v2/accounts/{id}/` updates the CloudAccount with id `{id}`
- `HTTP PUT /api/v2/accounts/{id}/` replaces the CloudAccount with id `{id}`
- `HTTP DELETE /api/v2/accounts/{id}/` deletes the CloudAccount with id `{id}`

Only the name of the CloudAccount can be changed via `HTTP PATCH` and `HTTP PUT`. All other values are effectively read-only by the HTTP API after creation.

Creating a CloudAccount via the HTTP API synchronously communicates with the relevant public cloud to verify access and with sources-api to update its Application availability status. Both of those calls must succeed for CloudAccount creation to complete, and cloudigrade will abort creation and respond with an appropriate error if either one fails.

### Kafka topics from sources-api

cloudigrade reads from the following Kafka topics and relies on sources-api to put appropriate messages on them:

- `ApplicationAuthentication.create`
- `Authentication.update`
- `Source.destroy`
- `Authentication.destroy`
- `Application.destroy`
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

Messages from the remaining `*.destroy` topics all result in the related CloudAccount being deleted, and all data tracked from the CloudAccount is lost.

Here is the set of Sources API calls needed to create, update, and delete a cloud account in the CI environment:

```
## Sources calls to create a cloud account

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


## Sources calls to update a cloud account

http --verify=no --auth $AUTH --body patch \
https://ci.cloud.redhat.com/api/sources/v3.0/authentications/$AUTHENTICATIONID \
password=$ARN2


## Sources calls to delete a cloud account

http --verify=no --auth $AUTH --body DELETE \
https://ci.cloud.redhat.com/api/sources/v3.0/sources/$SOURCEID
```

## CloudAccount.is_enabled

All CloudAccounts have an `is_enabled` state that can be read (but not set) by the HTTP API. Because all verification steps must complete successfully upon creation of a CloudAccount, all *new* CloudAccounts are created with `is_enabled` as true.

When a CloudAccount is not enabled, cloudigrade stops processing new data from the user's public cloud account. Historic data is not deleted, but any instances that were running at the time the CloudAccount was *disabled* are also immediately updated to act as though those instances were stopped. This prevents cloudigrade from erroneously tracking usage during the time when the CloudAccount is not enabled.

When a CloudAccount is reenabled after having been disabled, it performs a comprehensive describe of the user's public cloud account so that it can resume tracking its data.

### Authentication.update from sources-api

If cloudigrade receives an `Authentication.update` message but cannot verify the new authentication with the user's public cloud account, cloudigrade saves the new authentication but sets `is_enabled` to false and notifies sources-api to update the Application status to "unavailable".

If cloudigrade receives an `Authentication.update` message for a disabled CloudAccount and succeeds verifying the new authentication with the user's public cloud account, cloudigrade enables the CloudAccount and notifies sources-api to update the Application status to "available".

If cloudigrade receives an `Authentication.update` message for a CloudAccount we do not currently manage, and succeeds verifying that we are meant to manage it, it'll create a new CloudAccount, and notify sources it is available.

## Periodic Permissions Checking

Once a CloudAccount is enabled, cloudigrade starts a periodic task to run once every day to verify that the CloudAccount's authentication into its user's public cloud is still valid. If this task ever fails to verify access, the CloudAccount is disabled and notifies sources-api to update the Application status to "unavailable". When the CloudAccount is disabled, the periodic task is destroyed and will not run again until the CloudAccount is enabled.
