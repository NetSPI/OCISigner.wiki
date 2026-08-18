# Auth: API Key

## Table of Contents

- [Overview](#user-content-overview)
- [Setup and Retrieve Credentials](#user-content-setup-and-retrieve-credentials)
- [Plug Into OCISigner](#user-content-plug-into-ocisigner)
- [Run Test Credentials](#user-content-run-test-credentials)
- [Sign a Request](#user-content-sign-a-request)
- [Notes](#user-content-notes)

## Overview

API keys are long-lived credentials for OCI users.

- If you come from AWS, think of this like an IAM user access key workflow.
- If you come from GCP, think of this like a service-account key workflow.

In OCI, API keys are a public/private key pair. The private key is stored on your local filesystem, and OCI clients use that key to sign outgoing HTTP requests. That is why this profile requires a local private key path plus identity metadata.

This page will:

- Walk through where the API key credentials come from in OCI.
- Show how those values map to the OCISigner API Key profile fields.
- Demonstrate **Test Credentials**.
- Demonstrate signing a normal request.

## Setup and Retrieve Credentials

1. In OCI Console, go to **Identity & Security** and open your identity domain. Identity domains in OCI contain users, groups, and dynamic group principals.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_1.png" alt="Identity and Security landing" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Identity domain list in specific compartment.</em></p>

2. Navigate to "User management" and open the user you want to generate an API key for.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_2.png" alt="Identity domain list" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. User management in identity domain.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_3.png" alt="Domain users list" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. List of users in identity domain.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_4.png" alt="Selected user details" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Specific user details and API Keys tab.</em></p>

3. Generate or upload an API public key for that user.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_5.png" alt="Add API key action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. "Add API key" option.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_6.png" alt="Generated key preview" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Download generated API key pair.</em></p>

4. From the config preview, collect:
   - `tenancy` (Tenancy OCID)
   - `user` (User OCID)
   - `fingerprint`
   - `key_file` (private key path)

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_7.png" alt="Config preview values" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. OCI config preview showing required fields.</em></p>

5. On local systems, this is commonly represented in `~/.oci/config` plus a private key file.

```bash
cat /home/kali/Downloads/private_key
-----BEGIN PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQCwm1euHrT70xz0
[REDACTED]
-----END PRIVATE KEY-----

cat ~/.oci/config
[DEFAULT]
user=ocid1.user.oc1..aaaaa[REDACTED]
fingerprint=c6:da:[REDACTED]
tenancy=ocid1.tenancy.oc1..aaaa[REDACTED]
region=us-phoenix-1
key_file=/home/kali/Downloads/private_key
```

## Plug Into OCISigner

1. In OCISigner, create/select a profile and choose **Auth Type = API Key**.
2. Copy values from your OCI config preview (or `~/.oci/config`) into the profile.
3. Click **Save**.

### Field Reference

| Field | Required | Source |
|---|---|---|
| Region | Recommended | `region` (required for namespace probe via Test Credentials) |
| Tenancy OCID | Yes | `tenancy` |
| User OCID | Yes | `user` |
| Fingerprint | Yes | `fingerprint` |
| Private Key File | Yes | `key_file` or local private key path |
| Key Passphrase | Optional | only if private key is encrypted |

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_8.png" alt="API key profile populated" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 8. API Key profile populated in OCISigner.</em></p>

## Run Test Credentials

1. Click **Test Credentials** in the profile.
2. OCISigner sends a signed probe request to the namespace endpoint and logs the result.
3. Review status and see details in Logger.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_9.png" alt="Test credentials button and status" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 9. Test Credentials action in the profile UI.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_10.png" alt="Logger request entry" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 10. Test Credentials result summary.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_11.png" alt="Logger signed request details" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 11. Logger entry for signed credential test request.</em></p>

## Sign a Request

1. Confirm signing is enabled and the active profile is set correctly.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_12.png" alt="Signing settings enabled" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 12. Signing settings enabled before sending traffic.</em></p>

2. Send a request from Repeater or via Proxy.
3. Confirm headers are updated and signature is added.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_13.png" alt="Request sent from Repeater" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 13. Request sent from Repeater for signing.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-api-key/API_Key_14.png" alt="Signed request in Logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 14. Signed request recorded in Logger.</em></p>

## Notes

- If you already keep OCI credentials in `~/.oci/config`, consider [Auth: Config Profile](Auth-Config-Profile).
- You can also import profiles through **Import -> Auto** instead of manually copying fields. Review [Feature Notes](Feature-Notes)
- Never share private keys or raw tokens in screenshots or logs.
