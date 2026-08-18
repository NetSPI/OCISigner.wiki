# Auth: Session Token

## Table of Contents

- [Overview](#user-content-overview)
- [Setup and Retrieve Credentials](#user-content-setup-and-retrieve-credentials)
- [Plug Into OCISigner](#user-content-plug-into-ocisigner)
- [Run Test Credentials](#user-content-run-test-credentials)
- [Sign a Request](#user-content-sign-a-request)
- [Notes](#user-content-notes)

## Overview

Session Token auth is best for short-lived user credentials created through OCI CLI session workflows.

- If you come from AWS, this is similar to temporary STS-style credentials.
- If you come from GCP, this is similar to short-lived session credentials for a user context.

These credentials are stored on the local filesystem and include both a session token and a private key.

This page will:

- Show how to generate session credentials with OCI CLI.
- Show where the token and key files are stored locally.
- Show how to map those values into the OCISigner profile.
- Demonstrate **Test Credentials** and normal request signing.

## Setup and Retrieve Credentials

1. Make sure OCI CLI is installed, then run `oci session authenticate`.

```bash
oci session authenticate
```

Example interactive output (truncated):

```bash
Enter a region by index or name: 71 # for us-phoenix-1
Please switch to newly opened browser window to log in!
https://login.us-phoenix-1.oraclecloud.com/v1/oauth2/authorize?action=login&client_id=iaas_console&response_type=token+id_token&nonce=25e2753c-[TRUNCATED]&scope=openid&public_key=eyJrdHki[TRUNCATED]&redirect_uri=http%3A%2F%2Flocalhost%3A8181
Completed browser authentication process!
Enter the name of the profile you would like to create: TEST123
Config written to: /home/kali/.oci/config
```

2. Complete the browser sign-in flow shown by OCI CLI.
<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_3.png" alt="Session picker" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Choose to sign in with fresh profile.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_4.png" alt="Domain selection" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. Identity domain selection during sign-in.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_5.png" alt="Credential entry" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. User credential prompt for the selected domain.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_6.png" alt="Local callback success" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Local callback page indicating authorization completed.</em></p>

3. Collect values from the generated OCI config and session files.

On local systems, OCI CLI typically writes:

- Profile entry: `~/.oci/config`
- Session token and key: `~/.oci/sessions/<SESSION_NAME>/...`

```bash
cat ~/.oci/config
[TEST123]
fingerprint=c2:21:b5:58:c3:c3:53:7e:bf:72:5c:f0:e8:ce:e4:da
key_file=/home/kali/.oci/sessions/TEST123/oci_api_key.pem
tenancy=ocid1.tenancy.oc1..aaaaaaaagmctwyv2ud4mg6wnlanjpigtzeqid4cfe7dwtn2dzjon2snxfsaa
region=us-phoenix-1
security_token_file=/home/kali/.oci/sessions/TEST123/token

cat /home/kali/.oci/sessions/TEST123/oci_api_key.pem
-----BEGIN PRIVATE KEY-----
[REDACTED]
-----END PRIVATE KEY-----

cat /home/kali/.oci/sessions/TEST123/token
eyJraWQi...[REDACTED]...nZ48[REDACTED]
```

## Plug Into OCISigner

1. Choose `Auth Type = Session Token`.
2. Populate fields from your session profile.

For `Session Token`, you can provide either:

- token file path, or
- raw JWT token value

Token metadata (created/expiry) is parsed when you click **Save**.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_7.png" alt="Profile with session token values" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. Session Token profile with filepath for session token.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_8.png" alt="Token field and Save action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Token timestamps shown post-save.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_9.png" alt="Token timestamps after save" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. Session Token profile with raw token for session token. Masked feature enabled.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_10.png" alt="Token timestamps and signing mode" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 8. Token timestamps shown post-save.</em></p>

### Field Reference

| Field | Required | Source |
|---|---|---|
| Region | Recommended | `region` (required for namespace probe via Test Credentials) |
| Tenancy OCID | Yes | `tenancy` |
| Fingerprint | Yes | `fingerprint` |
| Private Key File | Yes | `key_file` |
| Key Passphrase | Optional | only if private key is encrypted |
| Session Token | Yes | `security_token_file` path or raw token value |

## Run Test Credentials

1. Click **Test Credentials** in the profile.
2. OCISigner sends a signed probe request to the namespace endpoint and logs the result.
3. Review status and signed request details in Logger.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_11.png" alt="Test Credentials button in profile" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 9. Test Credentials action in the Session Token profile.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_12.png" alt="Test result summary" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 10. Test Credentials result summary (HTTP status).</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_13.png" alt="Logger entry for test request" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 11. Logger entry for the signed credential test request.</em></p>

## Sign a Request

1. Confirm signing is enabled and the active profile is set correctly.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_14.png" alt="Signing enabled and active profile" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 12. Global signing and profile selection before sending traffic.</em></p>

2. Send a request from Repeater or via Proxy.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_15.png" alt="Request before signing" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 13. Repeater request before signature is applied.</em></p>

3. Confirm signature headers are added in Logger. Note the "keyId" portion of the signature header is the full session JWT token from our local filesystem.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-security-token/SESSION_TOKEN_16.png" alt="Signed request in logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 14. Signed request visible in Logger.</em></p>

## Notes

- In SDK mode, `Session Token` must point to an existing token file path.
- Session tokens do not auto-refresh. Re-run `oci session authenticate` when expired choosing the same profile name at the end.
- You need both the session token and the associated private key to sign requests.
- If you prefer using `~/.oci/config` directly, see [Auth: Config Profile](Auth-Config-Profile).
