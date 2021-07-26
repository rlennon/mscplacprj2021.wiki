Authors: Sharon, Sunoj

In order to secure the software supply chain from possible attacks, the container requires security protection. 
Anchore Open Source tool GitHub actions integration will add continuous compliance to the development toolchain.
This action invokes the grype scanner and returning the vulnerabilities found, and optionally fails if found a vulnerability with a configurable severity level.

As per the providers' documents, When using in the workflow this action quickly verifies files or containers' content after a build and before pushing, allowing PRs, or deploying updates.

## Benefits

* Runs locally, without sending data outbound - no credentials required!
* Speedy scan operations
* Scans both paths and container images
* Easy failure evaluation depending on vulnerability severity

## More Information
[For More Information Visit Here](https://github.com/marketplace/actions/anchore-container-scan)

## Analysing Results
* Navigate to the Security tab of this repository and hit enter
* Navigate to Code scanning alerts in the left nav menu and hit enter or click on the tab 'View alerts' on the main pane.
* All code scanning alerts can be available now if any.
* It is possible to analyze the report by filtering security tools, security rules, branches analyzed, the severity of the issue, and also possible to get a sorted result. 