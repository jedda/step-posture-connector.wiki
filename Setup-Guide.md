This article will walk you through some simple steps to get up and running with `step-posture-connector` and `step-ca`.

We'll assume you have a working online CA already setup with `step-ca` and will start with creation of ACME provisioners and adding webhooks. If you haven't already setup your `step-ca`, they have a great [https://smallstep.com/docs/step-ca/getting-started/#run-your-certificate-authority](Getting Started article here).

## Setting up a compatible ACME provisioner

The following steps will walk you through creating a Smallstep ACME provisioner compatible with `step-posture-connector` and an Apple device attestation challenge.

1. Add a new ACME provisioner for Apple format device attestation:

`step ca provisioner add attestation --type ACME --challenge device-attest-01`

2. Optionally, follow [https://smallstep.com/docs/step-ca/certificate-authority-server-production/](Smallstep's advice here) to randomise the provisioner name and echo out your directory URI:

`PROVISIONER_NAME=$(< /dev/urandom  LC_ALL=C tr -dc A-Za-z0-9 | head -c80)`

`step ca provisioner update attestation --name $PROVISIONER_NAME`

`echo /acme/$PROVISIONER_NAME/directory`

You now have a provisioner that can issue ACME certificates to your Apple devices with a suitable ACME Certificate Payload.

## Adding webhooks to your `step-ca` provisioner

The following steps will [https://smallstep.com/docs/step-ca/webhooks/](add a webhook) pointing at `step-posture-connector`.  You'll need to sub in your provisioner name (which you may have randomised with the commands above) as well as the IP or hostname pointing to your instance of `step-posture-connector`:

1. If you haven't already, follow the Smallstep guide to [https://smallstep.com/docs/step-ca/provisioners/#remote-provisioner-management](Enable Remote Provisioner Management) for your CA.

2. 

`step ca provisioner webhook add [provisioner_name] step-posture-connector --url https://[host or ip]:9443/`

Make sure to take note of the Webhook ID and Webhook Secret generated and printed by `step-ca`. You'll need to provide them in your `step-posture-connector` configuration.

## Generating a server certificate to use with `step-posture-connector`

1.
2. Optionally if you want to enable mutual TLS between `step-ca` and `step-posture-connector`, you'll also need to copy your CA across to a location accessible by `step-posture-connector`:

