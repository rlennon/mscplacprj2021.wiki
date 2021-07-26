# Performing Codacy Security Scan

The GitHub Actions Workflow contains scripts for checks out code, performs a Codacy security scan, and integrates the results with the GitHub Advanced Security code scanning feature. 

The Scan takes place when pushing events on the main and the 'develop' branches and pull requests on the main. It ignores all markdown and text files. The current version of the script avoids integration with Codacy for client-side tools, but it is possible if necessary.

## Steps
* Check out the repository to the GitHub Actions runner
* Execute Codacy Analysis CLI
* Generate a SARIF output with the security issues identified during the analysis

## Analysing Results

* Navigate to the Security tab of this repository and hit enter
* Navigate to Code scanning alerts in the left nav menu and hit enter or click on the tab 'View alerts' on the main pane.
* All code scanning alerts can be available now if any.
* It is possible to analyze the report by filtering security tools, security rules, branches analyzed, the severity of the issue, and also possible to get a sorted result. 