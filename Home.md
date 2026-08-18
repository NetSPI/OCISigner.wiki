# OCISigner Wiki

OCISigner is a Burp Suite extension that signs OCI HTTP requests using multiple authentication methods:

- Config Profile (Auto)
- API Key
- Session Token
- Instance Principal
- Resource Principal

Use this wiki to install the extension, configure profiles, and understand signing behavior.

## Credential Validation Note

> [!NOTE]
> For most credentials (with the exception of **Instance Principal**), **Test Credentials** validates by sending a signed probe request to the namespace endpoint.
> This is an Object Storage **GetNamespace** (`/n/`) request sent to the supplied region to confirm credential/signing behavior.
> Per OCI documentation [here](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/objectstoragepolicyreference.htm), **GetNamespace does not require authorization**, which makes it a good endpoint to validate credential handling regardless of granted permissions.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="./_images/home/OCI_NAMESPACE.png" alt="GetNamespace policy reference" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. OCI Object Storage policy reference showing GetNamespace access behavior.</em></p>

## Start Here

- [Installation and Setup](Installation-and-Setup)
- [Auth Method - Config Profile](Auth-Config-Profile)
- [Auth Method - API Key](Auth-API-Key)
- [Auth Method - Session Token](Auth-Security-Token)
- [Auth Method - Instance Principal (+ Delegation Token)](Auth-Instance-Principal)
- [Auth Method - Resource Principal](Auth-Resource-Principal)
- [Feature Notes](Feature-Notes)
- [Signature Notes and Highlights](Signature-Notes-and-Highlights)

## Quick Start

1. Install OCISigner in Burp.
2. Create a profile and choose an auth type.
3. Fill profile fields and click **Save**.
4. Click **Test Credentials**.
5. Set **Always Sign With** to the profile.
6. Send requests through Repeater or Proxy.

## Plugin View

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="./_images/home/dashboard.png" alt="OCISigner Dashboard" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. OCISigner dashboard overview in Burp.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="./_images/home/context-menu.png" alt="OCISigner Context Menu" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. OCISigner context menu entry from an HTTP message.</em></p>
