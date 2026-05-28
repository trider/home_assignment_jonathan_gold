Hey writer, we added a feature to Xray scans. 

- It’s a YAML config flag called block_on_critical_cve. 
- If they set it to true, the build fails immediately when a CVSS score of 9.0 or higher is found. 
- It throws error code 500. Oh wait, make sure to tell them that this only works on Xray version 3.85 or later. 
- If they try it on older versions, it will silently ignore the flag and they might think they are safe when they aren't. 
- They also need to make sure the JFrog CLI is authenticated, obviously."
