# Auth: Config Profile (Auto)

## Table of Contents

- [Overview](#user-content-overview)
- [Setup and Retrieve Credentials](#user-content-setup-and-retrieve-credentials)
- [Plug Into OCISigner](#user-content-plug-into-ocisigner)
- [Run Test Credentials](#user-content-run-test-credentials)
- [Sign a Request](#user-content-sign-a-request)
- [Notes](#user-content-notes)

## Overview

Config Profile (Auto) is best when you already maintain OCI CLI profiles and want OCISigner to reuse them directly.

- If you come from AWS, think of this like reusing named profiles from a shared config file.

OCI stores profile data in `~/.oci/config` by default. This auth type reads that profile and auto-detects whether it should sign with API key logic or session-token logic.

This page will:

- Show how config profiles are structured.
- Show how OCISigner uses `Config File` + `Config Profile`.
- Demonstrate **Test Credentials**.
- Demonstrate signing a normal request.

## Setup and Retrieve Credentials

1. Confirm your OCI config file exists and contains the profile you want to use. Review [Auth: API Key](Auth-API-Key) and [Auth: Session Token](Auth-Security-Token) for instructions on how to generate credentials that populate these profiles.

Example profile shapes:

```ini
[DEFAULT]
user=ocid1.user.oc1..example
fingerprint=11:22:33:...
tenancy=ocid1.tenancy.oc1..example
region=us-phoenix-1
key_file=/home/<user>/.oci/oci_api_key.pem

[BURP_SESSION]
tenancy=ocid1.tenancy.oc1..example
fingerprint=aa:bb:cc:...
region=us-phoenix-1
key_file=/home/<user>/.oci/sessions/BURP_SESSION/oci_api_key.pem
security_token_file=/home/<user>/.oci/sessions/BURP_SESSION/token
```

2. Note the key difference:

- Profiles with `security_token_file` are treated as session-token backed.
- Profiles without `security_token_file` are treated as API-key backed.

## Plug Into OCISigner

1. Choose `Auth Type = Config Profile (Auto)`.
2. Set `Config File` and `Config Profile`.
3. Optionally set profile-level `Region`.
4. Click **Save**.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_1.png" alt="Config Profile auth type and file/profile fields" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Config Profile selected with config file and profile name fields populated.</em></p>

### Field Reference

| Field | Required | Source |
|---|---|---|
| Region | Optional | profile-level fallback (used if selected config profile has no `region`) |
| Config File | Yes | usually `~/.oci/config` |
| Config Profile | Yes | profile section name (for example, `DEFAULT`) |

## Run Test Credentials

1. Click **Test Credentials** in the profile.
2. OCISigner sends a signed probe request to the namespace endpoint and logs the result.
3. Region resolution for this test uses:
   - profile `region` value from the selected OCI config profile first, then
   - `Region` from `Config File` only if the selected config profile does not define `region`.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_2.png" alt="Test Credentials action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. Test Credentials action in the Config Profile workflow.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_3.png" alt="Credential test status" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. Test Credentials result summary in the profile panel.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_4.png" alt="Logger view of signed test request" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Logger entry for the signed credential test request.</em></p>

## Sign a Request

1. Confirm signing is enabled and the active profile is set correctly.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_5.png" alt="Global signing enabled with active profile" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. Global signing and active profile selection before traffic is sent.</em></p>

2. Send a request from Repeater or via Proxy.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_6.png" alt="Request before signing in Repeater" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Repeater request before signature is applied.</em></p>

3. Confirm signature headers are added in Logger.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-config-profile/CONFIG_PROFILE_7.png" alt="Signed request in Logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. Signed request visible in Logger.</em></p>

## Notes

- If the selected profile contains `security_token_file`, OCISigner uses session-token provider logic. Otherwise, OCISigner uses API-key provider logic.
- For Test Credentials, the selected OCI config profile `region` is used first; `Region` from `Config File` is fallback.
- If you prefer entering credentials directly, use [Auth: API Key](Auth-API-Key) or [Auth: Session Token](Auth-Security-Token).
