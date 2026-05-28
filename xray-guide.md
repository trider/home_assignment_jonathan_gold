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
2. Each iteration can be found in the versions folder with the relevant version number.
3. Each version is annotated using Extended Markdown.
4. Footnotes in the file [V1](versions/_xray-guide_v1.md) both map all the relevant references to the original message/prompt. It also list comments with changes that need to be made.
5. [V3](_xray-guide_v3.md) Includes the prompt that generated the text in consolidates the footnotes from the previous V1 and [V2](versions/_xray-guide_v1.md)
6. [V4](versions/_xray-guide_v3.md) is the first version for human review and editing.
7. [V5](versions/_xray-guide_v3.md) was human edited. It was extended to include additional material, such as images and links. It also provided value contextual information that explain the feature in relation to JFrog, XRay, and related products. This ensures confidence AI didn't override the source truth provided by the engineering team.
8.  V6 is the final version including the code snippet. Note that this version contains no footnotes, and is located in the parent folder.