# Xray CVE Build Blocking: Configuration and Operations Guide 
**JFrog Xray Build Blocking** prevents infected code and risky assets entering your supply chain.  Xray scans your repos and project files. When it detects a vulnerability with  a CVSS score of 9.0 or higher, it immediately fails the build.

This article explains how configure and run this feature through the [JFrog Command Line Interface (CLI)](https://docs.jfrog.com/integrations/docs/jfrog-cli).

> **Note:** This feature is supported from Xray 3.85 and higher. Earlier Xray versions do not provide this functionality and ignores artifacts with dangerously high CVSS scores.

## **Understanding XRay**

Modern applications rely on a range of external assets including NPM packages, Docker images, Maven dependencies. These could contain undetected malware and vulnerabilities. 

[JFrog Xray](https://docs.jfrog.com/security/docs/xray) provides [Software Composition Analysis (SCA)](https://docs.jfrog.com/security/docs/scan-your-source-code) that scans builds assets and prevents infected assets and code  entering production. 

![](jf-xr-2.png) 

Xray assesses hazards according to the Critical Vulnerability and Exposures (CVE) standard and assigns them a cvss score between zero and ten. The higher on the scare the asset scores, the greater the risk. 

![](jf-xr-1.png) 

You can manage this feature from your JFrog portal. Developers can configure, extend, and manage CVE Build Blocking through the Jfrog CLI by editing their local Xray system.yaml file. This enables running XRay locally, on network services, or via cloud deployments.

## **Installation and Configuration**

To use Xray CVE Build Blocking:

1. Verify that Xray version 3.85 or later is installed  
2. In the JFrog CLI enable authentication:<br/>```jf config add```
3. In an editor, open ```system.yaml```
4. Set the ```xray_scan``` configuration parameters, as described in the Configuration parameters section.

## **Configuration Parameters**
Prevent malicious code infecting your software supply chain and entering production, configure XRay as described here. Now, when XRay detects a vulnerability with  a CVSS score of 9.0 or higher, it immediately fails the build and prevents downstream security incidents. To configure Xray, edit these parameters in Xray System YAML. 

```yaml
scan_settings:
    fail_on_scan: true
        block_on_critical_cve: true
        allow_grace_period: false
```

> **Note:** XRay System.yaml resides in `JFROG_HOME/xray/app` directory.

You set the parameters as described below.

| Parameter | Description | Value |
| :---- | :---- | :---- |
| fail\_on\_scan | Parent parameter that enables the feature | True/False |
| block\_on\_critical\_cve | Stops the build process when a critical CVE is detected | True/False |
| enforce\_critical\_block | Enables build failure enforcement for critical CVEs | True/False |


## **Scanning Builds**

When `enforce_critical_block` is set to `true`, at the command line,  type:

```bash
jf scan [path/to/files]
```
Where  `path/to/files` is a path on your file system, such as: 

Xray proceeds to:

- Scans the build for vulnerabilities.
- Assigns articats a CVSS score.   
- Fails build immediately when a qualifying vulnerability is detected with a score of 9.0 or higher
- Returns error code `500` to CLI

## Troubleshooting
When the build is not blocked, possible causes include:

| Issue | Resolution |
|---|---|
| Xray version earlier than 3.85 | Upgrade Xray to a supported version |
| JFrog CLI not authenticated | Reconfigure CLI authentication |
| No vulnerabilities with CVSS ≥ 9.0 detected | Verify scan results |
| Incorrect YAML structure | Ensure enforce_critical_block is nested under block_on_critical_cve |


## Best Practices
- Validate feature behavior in a test pipeline before production rollout
- Monitor build logs for returned error code 500
- Combine build blocking with organization-wide vulnerability management policies
- Periodically review CVSS threshold policies as part of your security governance process


<hr/>

## AI Usage Notes
1. The document was created with ChatGPT prompts through an iterative process. 
2. Each iteration is listed below and marked as V1 to V5, and sorted in reverse chronological order. This provides a full history of the changes made in the documentation process. While each iteration was commited to Git, including each individual version helps understand the writing processes without resorting to using diffs, which can be distracting and hard to follow.
3. Starting with the initial prompt, each iteration sought to improve the final result and reflect as closely as possible the intentions of original developer and JFrog documentation standards.
4. All iterations were annotated using Extended Markdown Footnotes. The footnotes were used to map AI generated text to the source quote and to indicate improvements. Each prompt is included in the relevant location.
5. In V3 footnotes were consumed by AI to produce a final consolidated version (V5) for human review and editing.
6. V5 was human edited. It was extended to include additional material, such as images and links. It also provided value contextual information that explain the feature in relation to JFrog, XRay, and related products. This ensures confidence AI didn't override the source truth provided by the engineering team.
7. V6 is the final version including the code snippet. Note that this version contains no footnotes.

<hr/>

# V5 Xray CVE Build Blocking: Configuration and Operations Guide [^17]

**JFrog Xray Build Blocking** prevents infected code and risky assets entering your supply chain.  Xray scans your repos and project files. When it detects a vulnerability with  a CVSS score of 9.0 or higher, it immediately fails the build.

This article explains how configure and run this feature through the [JFrog Command Line Interface (CLI)](https://docs.jfrog.com/integrations/docs/jfrog-cli).

> **Note:** This feature is supported from Xray 3.85 and higher. Earlier Xray versions do not provide this functionality and ignores artifacts with dangerously high CVSS scores.

## **Understanding XRay**

Modern applications rely on a range of external assets including NPM packages, Docker images, Maven dependencies. These could contain undetected malware and vulnerabilities. 

[JFrog Xray](https://docs.jfrog.com/security/docs/xray) provides [Software Composition Analysis (SCA)](https://docs.jfrog.com/security/docs/scan-your-source-code) that scans builds assets and prevents infected assets and code  entering production. 

![](jf-xr-2.png) 

Xray assesses hazards according to the Critical Vulnerability and Exposures (CVE) standard and assigns them a cvss score between zero and ten. The higher on the scare the asset scores, the greater the risk. 

![](jf-xr-1.png) 

You can manage this feature from your JFrog portal. Developers can configure, extend, and manage CVE Build Blocking through the Jfrog CLI by editing their local Xray system.yaml file. This enables running XRay locally, on network services, or via cloud deployments.

## **Installation and Configuration**

To use Xray CVE Build Blocking:

1. Verify that Xray version 3.85 or later is installed  
2. In the JFrog CLI enable authentication:<br/>```jf config add```
3. In an editor, open ```system.yaml```
4. Set the ```xray_scan``` configuration parameters, as described in the Configuration parameters section.

## **Configuration Parameters**

You set Xray configuration parameters by editing the Xray System YAML. This in located in `JFROG_HOME/xray/app`

**Example**
```yaml
xray_scan:
  block_on_critical_cve: true
  enforce_critical_block: true
```

You set the parameters as described below.

| Parameter | Description | Value |
| :---- | :---- | :---- |
| block\_on\_critical\_cve | Parent configuration section for critical CVE build blocking | True |
| enforce\_critical\_block | Enables build failure enforcement for critical CVEs when set to true | True |



## **Scanning Builds**

When `enforce_critical_block` is set to `true`, at the command line,  type:

```bash
jf scan [path/to/files]
```
Where  `path/to/files` is a path on your file system, such as: 

Xray proceeds to:

- Scans the build for vulnerabilities.
- Assigns articats a CVSS score.   
- Fails build immediately when a qualifying vulnerability is detected with a score of 9.0 or higher
- Returns error code `500` to CLI


# V4 Xray CVE Build Blocking: Configuration and Operations Guide  [^16]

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


# V3 Configuring Critical CVE Build Blocking in JFrog Xray [^14][^15]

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

<hr/>


# V2:Configuring Critical CVE Build Blocking in JFrog Xray [^12][^13]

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


[^1]: Didn't specify title
[^2]: Title doesn't match
[^3]: Not sure title necessary
[^4]: Doesn't match the feature as described, but does draw on original draft as reference.
[^5]: Reorganize structure and flow. Does originate from original. Serves as good basis for rewrite.
[^5.1]: This is mentioned, but repeated several times
[^5.2]: Implied in spec, but would rewrite as note.
[^6]: Redundant, resturcture content, add to different section. However, does pull from the original, would definetely 
consider merging into a single section with related info.
[^6.1]: Implied in spec, but here we get repetition.
[^7]: Needs to be earlier in doc.
[^8]: Really unclear
[^9]: Both incomplete, and in completely wrong place. Missing block_on_critical_cve parameter
[^10]: Needs to be part of general config section, poss subsection or highlighted note<br/><br/>
[^11]: Didn't specify any of these sections in original prompt. Very repiticous
[^12]: AI commonet on update: Good catch — the original structure implied enforce_critical_block was the primary feature flag. Here’s the corrected version with block_on_critical_cve as the main configuration section and enforce_critical_block nested beneath it.
[^13]: Based on updated prompt:  Rewrite guide. Main focus on block_on_critical_cve parameter not enforce_critical block. Make block_on_critical_cve parent of enforce_critical block. Update Yaml examples to match
[^14]: V3 consolidated version based on footnotes in V1 and V2
[^15]: V3 prompt: Read through footnotes in md file. Update into single version that takes all annotations into account.
[^16]: Final AI version. based on this prompt. Here is the revised version aligned more closely with typical JFrog documentation conventions: concise title, task-oriented structure, reduced conversational wording, simplified notes, and clearer operational behavior sections.
[^17]: Final human edited version with additional material added.