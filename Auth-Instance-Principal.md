# Auth: Instance Principal

## Table of Contents

- [Overview](#overview)
- [Setup and Retrieve Credentials](#setup-and-retrieve-credentials)
- [Plug Into OCISigner](#plug-into-ocisigner)
- [Run Test Credentials](#run-test-credentials)
- [Sign a Request](#sign-a-request)
- [Notes](#notes)

## Overview

Instance Principal auth is best for workloads tied to OCI Compute identity.

- If you come from AWS, this is similar to retrieving role credentials from EC2 IMDS.
- If you come from GCP, this is similar to retrieving identity material from Compute metadata.

In OCI, permissions for instance principal access are controlled by **dynamic groups** and IAM policies. Having access to identity material alone does not guarantee API permissions.
Unlike AWS or GCP where an IAM principal is *attached* to an instance, you can think of OCI as placing compute instances *into* dynamic groups which in turn have permissions. The decision of whether a compute instance is in a dynamic group is based off conditionals attached to the dynamic group.

This page will:

- Show how to retrieve instance identity material from IMDS.
- Show how to map those values into the OCISigner profile.
- Demonstrate **Test Credentials** and **Refresh Token**.
- Demonstrate signing a normal request.

## Setup and Retrieve Credentials

1. Start with an OCI Compute instance that has IMDS access enabled.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_1.png" alt="OCI compute instance" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. OCI Compute instance available for instance-principal testing.</em></p>

2. SSH to the target instance first so the metadata requests are executed from the host itself.

```bash
ssh -i /path/to/private_key opc@<INSTANCE_PUBLIC_IP>
```

3. Retrieve identity material from IMDS on that host.

For IMDSv2, include `Authorization: Bearer Oracle`.
For IMDSv1, use the same endpoints and commands without the header.

```bash
# X.509 material
curl -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/cert.pem
curl -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/key.pem
curl -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/identity/intermediate.pem

# Region + tenancy
curl -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/instance/regionInfo
curl -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/instance/tenantId
```

Useful shortcuts:

- `http://169.254.169.254/opc/v2/identity` returns identity material in a single response.
- `http://169.254.169.254/opc/v2/instance` returns broader instance metadata (including region context).

4. Save `cert.pem`, `key.pem`, and `intermediate.pem` to local files on the system running Burp/OCISigner.

## Plug Into OCISigner

1. Choose `Auth Type = Instance Principal`.
2. Set `Leaf Cert`, `Leaf Key`, and `Intermediate Certs`.
3. Set `Federation Endpoint` and optionally `Tenancy OCID`.
4. If you want to inspect federation traffic in Burp, enable `Proxy federation request` and set host/port. Note this proxy rule should only apply to the /v1/x509 request shown below and should be pointed to a port already actively proxying within Burp.
5. Click **Save**.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_2.png" alt="Instance Principal fields populated" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. Instance Principal profile populated with X.509 and federation settings.</em></p>

### Field Reference

| Field | Required | Source |
|---|---|---|
| Region | Conditionally required | used to derive endpoint when Federation Endpoint is blank |
| Leaf Cert | Yes (explicit mode) | IMDS `cert.pem` |
| Leaf Key | Yes (explicit mode) | IMDS `key.pem` |
| Key Passphrase | Optional | only if private key is encrypted |
| Intermediate Certs | Yes (current implementation) | IMDS `intermediate.pem` |
| Federation Endpoint | Conditionally required | host only (example: `https://auth.us-phoenix-1.oraclecloud.com`) |
| Proxy federation request | Optional | routes federation requests through Burp listener |
| Disable TLS verify (federation) | Optional | helpful when proxying federation through Burp CA |
| Tenancy OCID | Optional | can be derived from leaf cert subject (`OU=opc-tenant:...`) |

Federation endpoint notes:

- Commercial OCI often uses `https://auth.<region>.oraclecloud.com`.
- Government realms can use different domain components (for example `oraclegovcloud.com`) See the [following](https://docs.oracle.com/en-us/iaas/Content/gov-cloud/govfedramp.htm).

## Run Test Credentials

1. Click **Test Credentials** in the profile.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_3.png" alt="Test Credentials action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. Test Credentials action for Instance Principal profile.</em></p>

2. OCISigner performs manual federation to `/v1/x509` and retrieves a session token. Note the Disable TLS verify is checked in the iamge below unlike before in order to proxy through Burp Suite.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_4.png" alt="Test result with token populated" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Successful test with cached session token and timestamps populated.</em></p>

3. Review federation request/response in Logger if proxying is enabled.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_5.png" alt="Federation request in logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. Logger entry showing signed federation request to `/v1/x509`.</em></p>

How `/v1/x509` works in this workflow:

1. OCISigner builds a federation request containing the leaf certificate, intermediate certificate chain, and a newly generated session public key.
2. OCISigner signs the federation request using your leaf private key.
3. OCI returns a short-lived session token (JWT), which OCISigner stores as the cached session token.
4. Subsequent signed API requests use that session token and the generated session private key.

### Refresh Token

Use **Refresh Token** to force a new session token before expiry.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_6.png" alt="Refresh Token action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Refresh Token action in the Instance Principal profile.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_7.png" alt="Token timestamps updated" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. Token expiry/created timestamps updated after refresh.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_8.png" alt="Refresh request in logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 8. Logger entry for refreshed `/v1/x509` federation request.</em></p>

## Sign a Request

1. Confirm signing is enabled, a valid token is cached, and the active profile is correct.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_9.png" alt="Signing enabled and token present" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 9. Signing enabled with instance-principal token available.</em></p>

2. Send a request from Repeater or via Proxy.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_10.png" alt="Request before signing" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 10. Repeater request before signature is applied.</em></p>

3. Confirm signature headers are added in Logger.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-instance-principal/INSTANCE_PROFILE_11.png" alt="Signed request in logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 11. Signed request visible in Logger.</em></p>

## Notes

- Instance Principal test/refresh uses federation (`/v1/x509`) instead of the Object Storage namespace probe used by other auth methods.
- A session token alone is not sufficient across contexts; signing also depends on the generated session private key held in memory.
- In the UI, set the federation **host** (for example, `https://auth.us-phoenix-1.oraclecloud.com`); OCISigner appends `/v1/x509` during federation calls.
- If Federation Endpoint is not set, OCISigner derives one from region (`https://auth.<region>.oraclecloud.com`).
- `Proxy federation request` and `Disable TLS verify (federation)` are mainly for debugging traffic through Burp.
- For actual API authorization, the instance must still be covered by dynamic-group and IAM policy rules.
