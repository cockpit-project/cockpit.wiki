## Notes
* Allow an organization to set up container repositories and handle the permissions to those for a group of developers and allow those developers to pull and push from and to that repository.
* [Trello card](https://trello.com/c/TgkJXxKY/232-docker-image-registry-admin)

## Stories

**Sarah** is a part-time backend developer, part-time sysadmin at a mid-sized software developer consultancy. They have moved most of their development to a container-based model. A lot of the projects they are working on are not public, and she's valuing her customers privacy, so she needs a self-hosted solution.
She wants full control over what individuals or what teams gets view and write access to what repositories and images. Everyone in the company is authenticated against the company's domain controller.
Their development workflow go in 3 distinct phases: Development, Testing and Production. Images need to be able to move between those.

**Josh** and **Eric** are devops at Sarah's company. **Jane** is their team lead

**Greg** and **Frank** are on the company's QA-team. They look very similar, and people mix them up all the time.

## Workflows

This is a brand new repository server. It's joined to the domain hackershop.lan. **Sarah** logs in and creates the users "Josh", "Eric" and "Jane". She creates a repository called "Skyfield", same as the projects codename. Sarah gives all 3 users read/write access to the repository Skyfield.
**Greg and Frank** from the QA team needs access as well, in order to test the images. Sarah creates their users and adds them to the group "QA". She sets the ability for the group to have read only access to the repository.

Sarah then goes over to **Jane's** cubicle and let her know that everything is set up.
Jane fires up a terminal and run "docker login" against the domain address images.hackershop.lan
Jane logs in, tags an fedora base image (does she tag it Skylake?) and pushes it.

Jane then asks **Josh and Eric** the address to the server and asks them to pull the skylake image.
Eric makes some rudimentary changes, tags the image and pushes it to the server.

Two weeks later Greg is test-running the images, he tweaks a config file in the image to see if it does any difference to a thing that he's failing to get running. Apparently it doesn't, so he wants to pull it again. He accidentally writes push instead of pull, but since he only has write access he's unable to push his changes to the central repository. 

## Wireframes


## Implementation

 * Missing Functionality
   * Searching for images
   * Paginating and ordering results from API server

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

