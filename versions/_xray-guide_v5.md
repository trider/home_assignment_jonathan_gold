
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

## **Configuration Parameters** [^2]:

You set Xray configuration parameters by editing the Xray System YAML. This in located in `JFROG_HOME/xray/app`

> **Note**<br/>XRay System.yaml resides in `JFROG_HOME/xray/app` directory.

**To configure Xray, edit these parameters in Xray System YAML:**

```yaml
scan_settings: [^3]
  fail_on_scan:
    enabled: true
    block_on_critical_cve: true
    allow_grace_period: false
```
> **Note**<br/>To enable the feature set the parent ```fail_on_scan``` child parameter: ```enabled``` to ```true```. If this parameter is not set both ```block_on_critical_cve``` and ```allow_grace_period``` will be ignored.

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


[^1]:Second human edited version with additional material added.
[^2]:Inserted and updated as specified in assignment instructionss
[^3]:Reformarted and extended to ensure that ```fail_on_scan``` is the parent parameter. The only way to get this to work correctely is to add a child parameter. This was validated with online YAML tools and AI. In practice, this change would be verified by the project team.