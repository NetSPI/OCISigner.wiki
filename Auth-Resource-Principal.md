# Auth: Resource Principal

## Table of Contents

- [Overview](#user-content-overview)
- [Setup and Retrieve Credentials](#user-content-setup-and-retrieve-credentials)
- [Plug Into OCISigner](#user-content-plug-into-ocisigner)
- [Run Test Credentials](#user-content-run-test-credentials)
- [Sign a Request](#user-content-sign-a-request)
- [Notes](#user-content-notes)

## Overview

Resource Principal auth is best for workloads tied to OCI-managed resources such as Data Science, Functions, or other services that expose RPST material.

- If you come from AWS, this is similar to service-attached role credentials in services like AWS Lambda.

In OCI, permissions for resource principal access are controlled by **dynamic groups** and IAM policies. Having access to identity material alone does not guarantee API permissions.
Unlike AWS or GCP where an IAM principal is *attached* to a resource, you can think of OCI as placing resources *into* dynamic groups which in turn have permissions. The decision of whether a resource is in a dynamic group is based off conditionals attached to the dynamic group.

This page will:

- Show how to retrieve RPST material from an OCI Data Science notebook environment.
- Show how to map the RPST + private key values into OCISigner.
- Demonstrate **Test Credentials**.
- Demonstrate request signing behavior.

## Setup and Retrieve Credentials

The Resource Principal Session Token (RPST) and private key are typically exposed through environment variables in the runtime host.

1. In OCI Console, open **Data Science** and create a project.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_1.png" alt="Create Data Science project" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Data Science projects page with Create project action.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_2.png" alt="Project creation dialog" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. Create project dialog in Data Science.</em></p>

2. Open the project and create a notebook session.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_3.png" alt="Project details and create notebook session" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. Project details page with Create notebook session action.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_4.png" alt="Create notebook session dialog" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Notebook session creation dialog.</em></p>

3. After the notebook session is active, open it.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_5.png" alt="Notebook session actions menu" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. Notebook session actions menu with Open option.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_6.png" alt="Notebook launcher" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Data Science notebook launcher after opening the session.</em></p>

4. Open a terminal in the notebook host.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_7.png" alt="New terminal menu action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. Launcher menu showing Terminal creation action.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_8.png" alt="Terminal on notebook host" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 8. Interactive terminal running on the notebook host.</em></p>

5. Run the following commands to locate RPST and key material.

```bash
(base) bash-4.4$ env | grep Resource -i
OCI_RESOURCE_PRINCIPAL_VERSION=2.2
OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM=/etc/ssl/rp_key.pem
OCI_RESOURCE_PRINCIPAL_RPT_PATH=/20190101/notebookSessions/{id}/actions/getResourcePrincipalToken
OCI_RESOURCE_PRINCIPAL_RPST=/etc/ssl/security.token
OCI_RESOURCE_PRINCIPAL_REGION=us-phoenix-1
OCI_RESOURCE_PRINCIPAL_RPT_ID=ocid1.datasciencenotebooksession.oc1.phx.amaaa[REDACTED]
OCI_RESOURCE_PRINCIPAL_RPT_ENDPOINT=https://datascience.us-phoenix-1.oci.oraclecloud.com

(base) bash-4.4$ cat /etc/ssl/security.token
eyJraWQ[REDACTED]ro_KZIRoarqUOtADMaNw

(base) bash-4.4$ cat /etc/ssl/rp_key.pem
-----BEGIN RSA PRIVATE KEY-----
MIIEoQIBAAKCAQEAxFfjALziuL+KvRq33YI0p1tteYkj+BjlQzp1Kdd+dv9nE4Lv
[REDACTED]
-----END RSA PRIVATE KEY-----
```

## Plug Into OCISigner

1. Choose `Auth Type = Resource Principal`.
2. Provide `Private Key` and `RPST` (either as file paths or inline values).
3. Click **Save** to parse token timestamps.
4. Set `Region` if needed for your validation/signing workflow.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_9.png" alt="Resource Principal profile populated" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 9. Resource Principal profile populated before save.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_10.png" alt="Token timestamps after save" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 10. RPST token created/expiry fields after save.</em></p>

### Field Reference

| Field | Required | Source |
|---|---|---|
| Region | Recommended | `OCI_RESOURCE_PRINCIPAL_REGION` |
| Private Key | Yes | `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` (value or file path) |
| Key Passphrase | Optional | only if key is encrypted |
| RPST | Yes | `OCI_RESOURCE_PRINCIPAL_RPST` (value or file path) |

## Run Test Credentials

1. Click **Test Credentials** in the profile.
2. OCISigner sends a signed probe request to the namespace endpoint and logs the result.
3. Review status and signed request details in Logger.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_11.png" alt="Test Credentials action" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 11. Test Credentials action in Resource Principal profile.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_12.png" alt="Test result summary" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 12. Test Credentials result summary (HTTP status).</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/auth-resource-principal/RPST_13.png" alt="Signed test request in logger" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 13. Logger entry for signed credential test request.</em></p>

## Sign a Request

1. Confirm signing is enabled and the Resource Principal profile is selected.
2. Send a request from Repeater or via Proxy.
3. Confirm signature headers are added in Logger.

## Notes

- The walkthrough above uses Data Science as an example source of RPST material; other OCI resources expose similar variables with service-specific details.
- RPST and private key can be supplied either as direct values or file paths.
- Session material can be valid but unauthorized if dynamic-group and IAM policy mappings are missing.