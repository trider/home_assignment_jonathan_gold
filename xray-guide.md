# Configuring Critical CVE Build Blocking in JFrog Xray[^1][^2]

## Overview[^3]

JFrog Xray supports a security enforcement feature that automatically fails a build when critical vulnerabilities are detected during a scan. This capability helps teams prevent high-severity vulnerabilities from progressing through the CI/CD pipeline. [^4]

## Feature Availability

This feature is supported only in:[^5]

- JFrog Xray version 3.85 and later

If the configuration is used with earlier Xray versions:

- The configuration flag is silently ignored
- The build continues without enforcement
- Users may incorrectly assume protection is active

Before enabling this feature, verify that your Xray deployment is running version 3.85 or later.

## Prerequisites[^6]

Before using this feature, ensure the following requirements are met:

- JFrog Xray version 3.85 or later
- Authenticated JFrog CLI session
- Xray scanning enabled for the target build or artifact

## Configuration [^7]

To enable automatic build failure for critical CVEs, add the following parameter to your YAML configuration:

```yaml
enforce_critical_block: true
```

> Ensure you use the parameter name `enforce_critical_block: true` in the configuration guide.

When enabled, Xray immediately fails the build if it detects a vulnerability with:

- CVSS score 9.0 or higher [^8]

## Behavior

When a qualifying vulnerability is found:

- The scan stops immediately
- The build is marked as failed
- Xray returns error code `500`

## Example Configuration [^9]

```yaml
xray:
  enforce_critical_block: true
```

## CLI Authentication [^10]

Ensure the JFrog CLI is authenticated before running scans.

Example:

```bash
jf config add
```

After authentication, run your scan command as usual.

## Troubleshooting [^11]

### Feature Does Not Trigger

Possible causes include:

| Issue | Resolution |
|---|---|
| Xray version earlier than 3.85 | Upgrade Xray to a supported version |
| JFrog CLI not authenticated | Reconfigure CLI authentication |
| No vulnerabilities with CVSS ≥ 9.0 detected | Verify scan results and CVSS scores |
| Incorrect YAML parameter | Ensure `enforce_critical_block: true` is used exactly as documented |

## Best Practices

- Validate your Xray version before rollout
- Test the feature in a non-production pipeline first
- Monitor build logs for returned error codes
- Combine this enforcement with organizational security policies

## Additional Notes

Because unsupported Xray versions silently ignore the configuration flag, organizations should validate feature behavior during implementation to avoid false assumptions about pipeline protection.

[^1]: Didn't specify title
[^2]: Title doesn't match
[^3]: Not sure title necessary
[^4]: Doesn't matches the feature as described
[^5]: Reorganize structure and flow
[^6]: Redundant, resturcture content, add to different section
[^7]: Needs to be earlier in doc
[^8]: Really unclear
[^9]: Both incomplete, and in completely wrong place. Missing block_on_critical_cve parameter
[^10]: Needs to be part of general config section, poss subsection or highlighted note
[^11]: Didn't specify any of these sections in original prompt. Very repiticous