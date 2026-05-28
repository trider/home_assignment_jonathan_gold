
# V4 Xray CVE Build Blocking: Configuration and Operations Guide  [^1]

## Overview

Xray supports build blocking based on critical CVE detection during security scans.

When enabled, Xray immediately fails a build if a detected vulnerability has a CVSS score of 9.0 or higher.

The feature is configured through the block_on_critical_cve YAML configuration section.

## Supported Versions

This feature is supported in:

- Xray version 3.85 and later

Earlier Xray versions silently ignore the configuration parameters.

## Prerequisites

Before configuring CVE build blocking, ensure the following:

- Xray version 3.85 or later is installed
- JFrog CLI is configured and authenticated
- Xray scanning is enabled for the target build or artifact

## Configure CVE Build Blocking

To enable build blocking for critical CVEs, configure the block_on_critical_cve section as follows:

yaml id="a8m2kx" block_on_critical_cve:   enforce_critical_block: true 

> Ensure you use the parameter name enforce_critical_block: true in the configuration guide.

## Configuration Parameters

| Parameter | Description |
|---|---|
| block_on_critical_cve | Parent configuration section for critical CVE build blocking |
| enforce_critical_block | Enables build failure enforcement for critical CVEs when set to true |

## Operational Behavior

When enforce_critical_block is enabled:

- Xray scans the build for vulnerabilities
- Vulnerabilities with a CVSS score of 9.0 or higher are classified as critical
- The build fails immediately after a qualifying vulnerability is detected
- Xray returns error code 500

## Example Configuration

The following example enables critical CVE build blocking for an Xray scan operation:

yaml id="x0n3wp" xray_scan:   block_on_critical_cve:     enforce_critical_block: true 

## Configure JFrog CLI Authentication

Before running scans, authenticate the JFrog CLI.

Example:

bash id="n0r2et" jf config add 

After authentication is complete, run the scan command as part of your CI/CD workflow.

## Notes

- Earlier Xray versions ignore the block_on_critical_cve configuration section without generating an error
- Validate the configuration in a non-production environment before rollout
- Monitor build logs for returned error code 500


[^1]: 1st Human Version based on Final AI version. based on this prompt. Aligned more closely with typical JFrog documentation conventions: concise title, task-oriented structure, reduced conversational wording, simplified notes, and clearer operational behavior sections.
