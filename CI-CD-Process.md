# Code-Coverage
The first job of the workflow is to generate a code coverage report using [jacoco-badge-generator](https://github.com/marketplace/actions/jacoco-badge-generator). The generated report can be accessed from the target folder of this repository, and a badge generated will be there, if any, in the .github/badges folder. 

# Codacy Security Scan
The GitHub Actions Workflow contains scripts for checks out code, performs a Codacy security scan, and integrates the results with the GitHub Advanced Security code scanning feature.

The Scan takes place when pushing events on the main and the 'develop' branches and pull requests on the main. The details can be found [here](https://github.com/rlennon/mscplacprj2021/wiki/Codacy-Security-Scan).

The workflow actions fail when any vulnerabilities are found in the scan and the team will be notified.

# Docker Build, Scan, Push

## Anchore Container Scan
Before pushing the Docker image to the private DockerHub repository scripts for [Anchore Container Scan](https://github.com/marketplace/actions/anchore-container-scan) will be executed. 

This action invokes the grype scanner and returning the vulnerabilities found, and optionally fails if found a vulnerability with a configurable severity level. Again notification will be sent to the team in the event of a failure.

## Publishing the Docker image in Private DockerHub Repository

This project has enabled the feature of publishing the Docker Image build to a private DockerHub repository as part of the CI/CD pipeline. This part of the workflow script is adapted from [Build and push Docker images](https://github.com/marketplace/actions/build-and-push-docker-images).

## Requirements
Follow the below steps if not having a private DockerHub Repository.
1. Create a DockerHUub Account with a Unique ID by visiting [DockerHub](https://hub.docker.com/) and following the steps. 
2. log in to the account 
3. Click Repositories and click create new
4. Fill the fields for user ID, project name, an optional description, and Check Private.
5. From [Account Security](https://hub.docker.com/settings/security) create New Access Token for GitHub by following the instructions there. The token created must be saved for future use.
6. In GitHub goto the settings of the project Repository and click Secrets and create new Repository Secrets:
    * DOCKER_USERNAME (Value = DockerHub user ID), 
    * DOCKER_PASSWORD (Value = Acces Token value), 
    * DOCKER_REPO (Value = Name of The Private DockerHub Repository)

The actions workflow will push the image created to the DockerHub repository when a push event happens to the main branch. Please have a look at the file for other features enabled like tags, versioning.