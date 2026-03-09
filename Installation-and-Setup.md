# Installation and Setup

## Requirements

- Burp Suite version with Montoya API support
- Java 21+ for local builds
- Match the release artifact to your runtime (for example, `jdk21` jar for Java 21 runtime)

## Install from GitHub Releases (Recommended)

1. Download the latest OCISigner release from:
   - https://github.com/NetSPI/OCISigner/releases
2. Pick the jar compiled for your Burp Java runtime:
   - `*-jdk[VERSION].jar` for Burp running on Java VERSION
3. In Burp, go to `Extensions` -> `Installed` -> `Add`.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/installation-setup/EXTENSION_SETUP_1.png" alt="Burp Extensions Installed tab" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Burp Extensions tab with Add action.</em></p>
4. Find the JAR downloaded from releases on the local filesystem.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/installation-setup/EXTENSION_SETUP_2.png" alt="Select downloaded release JAR" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. File picker selecting release JAR.</em></p>
5. Set `Extension type` to `Java`, then select the downloaded release jar.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/installation-setup/EXTENSION_SETUP_3.png" alt="Extension load parameters" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. Extension load dialog before confirming.</em></p>
6. Click `Next` and confirm the extension appears in the Installed list.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/installation-setup/EXTENSION_SETUP_4.png" alt="Loaded extension in Installed list" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. OCISigner loaded in Burp Extensions list.</em></p>

## Build Locally and Install

1. Build:

```bash
mvn clean package
```

2. In Burp: `Extensions` -> `Installed` -> `Add`.
3. Set `Extension type` to `Java`.
4. Select `target/OCISigner-*-all.jar`.

## Post-Install Verification

1. Confirm a new **OCISigner** tab appears.
2. Create a test profile and click **Save**.
3. Click **Test Credentials** for that profile.
4. Set **Always Sign With** and send a Repeater request.
5. Confirm request contains an `Authorization` signature header.

## Recommended First-Time Setup

1. Start with **Config Profile (Auto)** if you already use OCI CLI profiles.
2. Set a valid `Region` in the profile if your auth mode requires endpoint checks.
3. Leave **Update timestamp** enabled.
4. Keep **Only sign in-scope requests** enabled to avoid accidental cross-host signing.

## Common Issues

### Extension does not load

- Verify Java runtime compatibility with the selected jar.
- Use a `jdk[VERSION]` release build if Burp runs Java [VERSION].

### Test Credentials returns missing fields

- Validate required profile fields for the selected auth type.
- For Config Profile, verify both config path and profile name.

### Proxy traffic not signed

Check all of the following:

- `Signing Enabled` is on
- `Always Sign With` is set
- `Only sign in-scope requests` does not filter target
- `Only sign if Authorization exists` is set as intended

### Config profile import finds nothing

- Auto import checks only `~/.oci/config`.
- Use File import if your config is elsewhere.
