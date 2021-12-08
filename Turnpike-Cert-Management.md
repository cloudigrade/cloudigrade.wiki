# Certificate Creation

In order to use turnpike with certificate authentication we must first create a cert. Most of this is [documented](https://source.redhat.com/groups/public/identity-access-management/identity__access_management_wiki/how_to_client_signing_cert_workflow_in_rhcs) but I'll summarize here.

0. Make sure you are on the VPN
1. `docker pull images.paas.redhat.com/it-iam/rhcs-firefox-workaround:latest`
2. `mkdir /tmp/rhcs-request && cd "$_" `
3. 
```
docker run --net=host --add-host=ca.corp.redhat.com:10.4.203.53 \
-v /tmp/rhcs-request:/output:Z \
-it images.paas.redhat.com/it-iam/rhcs-firefox-workaround:latest \
/bin/bash
```
4. `cd /files/`
5. `./wrapper_script_msg cloudigrade-turnpike Stage 'Your Name' yname@redhat.com 0001234567`
The parameters you pass it are `cert_name env name email phone_number`
6. `cp *.key /output/`

In a couple of hours you'll receive an email from pki@redhat.com with the cert. 

[App-interface](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/15037/diffs) must also be updated so the x509 subject in turnpike matches that of the cert/ 

# Testing Certificates

Try making a request using the cert to: https://mtls.internal.cloud.stage.redhat.com/RHClientCertTestPage

```sh
http \
    --proxy=https:http://squid.corp.redhat.com:3128 \
    --cert=cloudigrade-turnpike-stage.crt --cert-key=cloudigrade-turnpike-stage.key \
    https://mtls.internal.cloud.stage.redhat.com/RHClientCertTestPage
```
```sh
curl -i \
    --proxy http://squid.corp.redhat.com:3128 \
    --cert cloudigrade-turnpike-stage.crt --key cloudigrade-turnpike-stage.key \
    --url https://mtls.internal.cloud.stage.redhat.com/RHClientCertTestPage
```
The response should be HTML with some very rudimentary diagnostic information.

Search the CoreOS Slack for "RHClientCertTestPage" for more information.

# Certificate Revocation

Unfortunately there is no self serve way to revoke a cert, according to IT:

> Only agents can revoke a certificate. So please open ticket with IT Support in the future when need to revoke a certificate.