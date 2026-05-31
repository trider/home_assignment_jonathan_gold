<hr/>

# Original prompt

> Based on raw, messy Slack message provided by an Xray developer about a brand-new security feature, help me write a structured user guide based on the developer's note. Explicity add this constraint to the document: "Ensure you use the parameter name enforce_critical_block: true in the configuration guide. <br/>
> "Hey writer, we added a feature to Xray scans. It’s a YAML config flag called block_on_critical_cve. If they set it to true, the build fails immediately when a CVSS score of 9.0 or higher is found. It throws error code 500. Oh wait, make sure to tell them that this only works on Xray version 3.85 or later. If they try it on older versions, it will silently ignore the flag and they might think they are safe when they aren't. They also need to make sure the JFrog CLI is authenticated, obviously."

<hr/>

# V1: Configuring Critical CVE Build Blocking in JFrog Xray[^1][^2]

## Overview[^3]

JFrog Xray supports a security enforcement feature that automatically fails a build when critical vulnerabilities are detected during a scan. This capability helps teams prevent high-severity vulnerabilities from progressing through the CI/CD pipeline. [^4]

## Feature Availability

This feature is supported only in:[^5]

- JFrog Xray version 3.85 and later [^6]

If the configuration is used with earlier Xray versions: [^7]

- The configuration flag is silently ignored
- The build continues without enforcement
- Users may incorrectly assume protection is active

Before enabling this feature, verify that your Xray deployment is running version 3.85 or later.

## Prerequisites[^8]

Before using this feature, ensure the following requirements are met:

- JFrog Xray version 3.85 or later [^9]
- Authenticated JFrog CLI session
- Xray scanning enabled for the target build or artifact

## Configuration [^10]

To enable automatic build failure for critical CVEs, add the following parameter to your YAML configuration:

```yaml
enforce_critical_block: true
```

> Ensure you use the parameter name `enforce_critical_block: true` in the configuration guide.

When enabled, Xray immediately fails the build if it detects a vulnerability with:

- CVSS score 9.0 or higher [^11]

## Behavior

When a qualifying vulnerability is found:

- The scan stops immediately
- The build is marked as failed
- Xray returns error code `500`

## Example Configuration [^12]

```yaml
xray:
  enforce_critical_block: true
```

## CLI Authentication [^13]

Ensure the JFrog CLI is authenticated before running scans.

Example:

```bash
jf config add
```

After authentication, run your scan command as usual.

## Troubleshooting [^14]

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
[^2]: Title doesn't match. Although, reasonable assumption from original.
[^3]: Not sure title necessary, but reasonably accurate interpretation of original brief.
[^4]: Doesn't match the feature as described, but does draw on original draft as reference.
[^5]: Does originate from original. Serves as good basis for rewrite. Need to reorganize structure and flow. 
[^6]: Extracted from original. This is mentioned, but repeated several times. Needs consolidation in future draft.
[^7]: Implied in spec, but would rewrite as note.
[^8]: Redundant, resturcture content, add to different section. However, does pull from the original, would definetely 
consider merging into a single section with related info.
[^9]: Implied in spec, but here we get repetition. Needs consolidation in future draft.
[^10]: Does conform to original quote. Needs to be earlier in doc. 
[^11]: Derived from source. However, Really unclear
[^12]: Both incomplete, and in completely wrong place. Missing block_on_critical_cve parameter. Requires fixing
[^13]: Does originate in original. Needs to be part of general config section, poss subsection or highlighted note. Derived from original
[^14]: Didn't specify any of these sections in original prompt. However, does contain useful material that could be included following AI/human editing.