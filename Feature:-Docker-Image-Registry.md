## Notes
* Allow an organization to set up container repositories and handle the permissions to those for a group of developers.
* [Trello card](https://trello.com/c/TgkJXxKY/232-docker-image-registry-admin)
* Handle repositories
* Handle image access per user and/or per group
* Basic pull/push for all users/developers

## Stories

**Sarah** is a part-time backend developer, part-time sysadmin at a mid-sized software developer consultancy. They have moved most of their development to a container-based model. A lot of the projects they are working on are not public, and she's valuing her customers privacy, so she needs a self-hosted solution.
She wants full control over what individuals or what teams gets view and write access to what repositories and images. Everyone in the company is authenticated against the company's domain controller.
Their development workflow go in 3 distinct phases: Development, Testing and Production. Images need to be able to move between those.

**Josh** and **Eric** are devops at Sarah's company.

**Jane** is part of Josh team lead at Sarah's company.

## Workflows

## Wireframes

## Prior art

* OpenShift registry: registry, imagestream and auth components
* [Suse Portus](https://github.com/SUSE/Portus)
* [CoreOS Enterprise Registry](https://quay.io/tour/)
* Docker Hub Trusted Registry
* [Google Enterprise Registry](https://cloud.google.com/container-registry/)
* [Amazon Registry](https://aws.amazon.com/ecr/)
* Former Artifact Repositories
* [JFrog Artifactory](https://www.jfrog.com/artifactory/) 
* [Sonatype Nexus](http://www.sonatype.org/nexus/)

## Feedback

