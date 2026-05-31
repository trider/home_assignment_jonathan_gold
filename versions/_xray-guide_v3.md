<hr/>

# Original prompt

>  Read through footnotes in md file. Update into single version that takes all annotations into account.[^1]

<hr/>

# V3 Configuring Critical CVE Build Blocking in JFrog Xray

JFrog Xray supports a configuration option that automatically fails a build when critical vulnerabilities are detected during a scan.

The feature is configured using the `block_on_critical_cve` section in the YAML configuration.

## Requirements

Before enabling this feature, ensure the following requirements are met:

- JFrog Xray version 3.85 or later
- Authenticated JFrog CLI session
- Xray scanning enabled for the target build or artifact

> This feature is supported only in Xray version 3.85 and later. Earlier versions silently ignore the configuration, which may result in builds continuing without enforcement.

## Configuration

Use the `block_on_critical_cve` configuration section to enable automatic build failure for critical vulnerabilities.

### YAML Configuration

```yaml
block_on_critical_cve:
  enforce_critical_block: true
```

> Ensure you use the parameter name `enforce_critical_block: true` in the configuration guide.

## Behavior

When `enforce_critical_block` is set to `true`:

- Xray scans the build for vulnerabilities
- Vulnerabilities with a CVSS score of 9.0 or higher are treated as critical
- The build fails immediately when a qualifying vulnerability is detected
- Xray returns error code `500`

## Example Configuration

```yaml
xray_scan:
  block_on_critical_cve:
    enforce_critical_block: true
```

## JFrog CLI Authentication

Ensure the JFrog CLI is authenticated before running scans.

Example:

```bash
jf config add
```

After authentication, run the scan command as part of your CI/CD workflow.

## Notes

- Earlier Xray versions silently ignore the `block_on_critical_cve` configuration section
- Validate the feature behavior in a test environment before enabling it in production pipelines
- Monitor build logs for returned error code `500`

[^1]: V3 consolidated version based on footnotes in V1 and V2