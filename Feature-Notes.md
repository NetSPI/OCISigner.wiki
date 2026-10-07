# Feature Notes

## Table of Contents

- [Signature Calculator](#user-content-signature-calculator)
- [Profile Configuration Options](#user-content-profile-configuration-options)
- [Import and Auto Profiles](#user-content-import-and-auto-profiles)
- [Debug and Error Options](#user-content-debug-and-error-options)
- [Manual Mode](#user-content-manual-mode)
- [Related](#user-content-related)

## Signature Calculator

The Signature Calculator is useful when you want to preview how OCISigner signs a request before replaying traffic.

- Open it from the **Static Credentials Configuration** area.
- Paste a raw HTTP request and compute a signature preview.
- Use the output to compare expected vs actual signed headers during troubleshooting.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/SIG_CALC_1.png" alt="Signature Calculator launch point" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 1. Signature Calculator launch point in the profile panel.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/SIG_CALC_2.png" alt="Signature Calculator request/signature preview" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 2. Signature Calculator preview for a pasted HTTP request.</em></p>

## Profile Configuration Options

These options control how and when requests are signed.

These toggles apply immediately; they are not gated by **Save**.

### Global Behavior

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/GLOBAL_SETTING_OPTIONS.png" alt="Global profile behavior options" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 3. Global signing controls and active profile selection.</em></p>

- **Signing Enabled**: toggles all request signing on/off.
- **Always Sign With**: selects the active profile used for request processing.

### Per-Profile Behavior

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/ROFILE_CONFIG_OPTIONS.png" alt="Per-profile behavior options" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 4. Per-profile signing behavior options.</em></p>

- `[Default: Off]` **Only sign in-scope requests**: limits signing to Burp Target scope. If nothing is in scope, requests are not signed.
- `[Default: On]` **Only sign if Authorization exists**: signs only requests that already contain an `Authorization` header.
- `[Default: On]` **Update timestamp**: refreshes `date` / `x-date` before signing.

## Import and Auto Profiles

OCISigner supports importing OCI profiles into profile management when you do not want to configure every field manually.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/AUTO_IMPORT_1.png" alt="Open import workflow" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 5. Import action from profile management.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/AUTO_IMPORT_2.png" alt="Auto and File import options" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 6. Import source options: Auto or File.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/AUTO_IMPORT_3.png" alt="Select profiles to import" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 7. Import dialog with selectable OCI profiles.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/AUTO_IMPORT_4.png" alt="Imported profiles in list" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 8. Imported profiles available in profile management.</em></p>

- **Import -> Auto** checks only `~/.oci/config`.
- **Import -> File** loads a config file from another location.
- Imported profiles are created as [Config Profile (Auto)](Auth-Config-Profile), which auto-detects API-key-backed vs session-token-backed sections itself -- not as API Key profiles, even for plain API-key sections.
- Imported profiles can be edited and saved like any other profile, including switching Auth Type afterward if you'd rather enter static credentials directly.

## Debug and Error Options

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/LOGGING_1.png" alt="Log level control" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 9. Log-level setting in global controls.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/LOGGING_2.png" alt="Extension output view" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 10. Extension output/log view for troubleshooting.</em></p>

- OCISigner exposes multiple logging verbosity levels.
- Debug output is written to the extension Output/Error panels in Burp.
- If signing fails, OCISigner forwards the original request unchanged.

## Manual Mode

By default, OCISigner uses OCI Java SDK/provider signing behavior for outgoing requests.

Use **Manual (custom)** when you want to explicitly control signing details, such as:

- signing algorithm selection,
- which headers are included in the signature, or
- other non-default behavior for advanced testing.

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/MANUAL_MODE_1.png" alt="Manual mode selection in profile settings" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 11. Manual (custom) option selected for profile signing behavior.</em></p>

<p align="center" style="margin: 0.35em 0 0 0;">
  <img src="_images/feature-notes/MANUAL_MODE_2.png" alt="Manual mode signing configuration fields" />
</p>
<p align="center" style="margin: 0.15em 0 1em 0;"><em>Figure 12. Manual mode fields for custom signature configuration.</em></p>

## Related

- For signing behavior specifics (timestamp precedence, body-header rules, and Object Storage exceptions), see [Signature Notes and Highlights](Signature-Notes-and-Highlights).
