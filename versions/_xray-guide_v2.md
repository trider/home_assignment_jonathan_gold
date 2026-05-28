<hr/>

# Original prompt

> Based on updated prompt:  Rewrite guide. Main focus on block_on_critical_cve parameter not enforce_critical block. Make block_on_critical_cve parent of enforce_critical block. Update Yaml examples to match [^1]

<hr/>

# V2:Configuring Critical CVE Build Blocking in JFrog Xray

## Overview

JFrog Xray supports a configuration option that automatically fails a build when critical vulnerabilities are detected during a scan. This feature helps prevent artifacts containing severe security risks from progressing through the CI/CD pipeline.

The feature is configured using the block_on_critical_cve section in the YAML configuration.

## Feature Availability

This feature is supported only in:

- JFrog Xray version 3.85 and later

If the configuration is used with earlier Xray versions:

- The configuration is silently ignored
- The build continues without enforcement
- Users may incorrectly assume the protection is active

Before enabling this feature, verify that your Xray deployment is running version 3.85 or later.

## Prerequisites

Before configuring this feature, ensure the following requirements are met:

- JFrog Xray version 3.85 or later
- Authenticated JFrog CLI session
- Xray scanning enabled for the target build or artifact

## Configuration

The block_on_critical_cve configuration section controls whether builds fail when critical CVEs are detected.

### YAML Configuration

yaml id="5zv92x" block_on_critical_cve:   enforce_critical_block: true 

> Ensure you use the parameter name enforce_critical_block: true in the configuration guide.

## Configuration Behavior

When enforce_critical_block is set to true:

- Xray scans the build for vulnerabilities
- Any vulnerability with a CVSS score of 9.0 or higher is considered critical
- The build fails immediately upon detection
- Xray returns error code 500

## Example Configuration

The following example enables critical CVE enforcement:

yaml id="0xq31p" xray_scan:   block_on_critical_cve:     enforce_critical_block: true 

## CLI Authentication

Ensure the JFrog CLI is authenticated before running scans.

Example:

bash id="6rj71m" jf config add 

After authentication, run the scan command as part of your CI/CD workflow.

## Troubleshooting

### The Build Does Not Fail

Possible causes include:

| Issue | Resolution |
|---|---|
| Xray version earlier than 3.85 | Upgrade Xray to a supported version |
| JFrog CLI not authenticated | Reconfigure CLI authentication |
| No vulnerabilities with CVSS ≥ 9.0 detected | Verify scan results |
| Incorrect YAML structure | Ensure enforce_critical_block is nested under block_on_critical_cve |

### Configuration Is Ignored

Older Xray versions silently ignore the block_on_critical_cve configuration section. Always validate the Xray version before enabling enforcement policies.

## Best Practices

- Validate feature behavior in a test pipeline before production rollout
- Monitor build logs for returned error code 500
- Combine build blocking with organization-wide vulnerability management policies
- Periodically review CVSS threshold policies as part of your security governance process

<hr/>

# V1: Configuring Critical CVE Build Blocking in JFrog Xray[^1][^2]

## Overview[^3]

JFrog Xray supports a security enforcement feature that automatically fails a build when critical vulnerabilities are detected during a scan. This capability helps teams prevent high-severity vulnerabilities from progressing through the CI/CD pipeline. [^4]

## Feature Availability

This feature is supported only in:[^5]

- JFrog Xray version 3.85 and later [^5.1]

If the configuration is used with earlier Xray versions: [^5.2]

- The configuration flag is silently ignored
- The build continues without enforcement
- Users may incorrectly assume protection is active

Before enabling this feature, verify that your Xray deployment is running version 3.85 or later.

## Prerequisites[^6]

Before using this feature, ensure the following requirements are met:

- JFrog Xray version 3.85 or later [^6]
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

[^1]: AI Response on updated prompt: Good catch — the original structure implied enforce_critical_block was the primary feature flag. Here’s the corrected version with block_on_critical_cve as the main configuration section and enforce_critical_block nested beneath it.

[V2](versions/_xray-guide_v1.md)
