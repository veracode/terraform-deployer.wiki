Welcome to Veracode Seek & Deploy Terraform-Deployer Wiki, where you can (hopefully) find all the information you need about the projects.  

# Official Source Location

The official Git Repo of this project is located here at: [GitHub](https://github.com/veracode/terraform-deployer), because that's where Veracode graciously allowed me to release this code as Open Source.  I have since forked that repository here to [GitLab](https://gitlab.com/seek-and-deploy/terraform-deployer) because of GitLab's superior (in my opinion) development environment, including pipelines (all of which, ironically, I came to know and love while still at Veracode!)

Should Veracode ever decide to open up a Gitlab.com presence for their Open Source projects, I'll gladly move this under their auspices.  For now, my main development takes place here, and when I release anything new, it will be pushed over to GitHub as well to ensure that location is up to date.
    
# Goals
The goal of Veracode terraform-deployer is to offer a generic gitlab-based project to bootstrap you and your team into AWS.  We offer a very basic Python-based deployer application which wraps around Terraform as the infrastructure orchestration piece, and allows you to add your applications, complete with their configuration management code, infrastructure code, and anything else necessary, as simple plugins to the deployer itself.

#About me
I am a former Veracoder who got frustrated with the disjointed way every project approached solving identical problems in different ways which were incompatible with each other. After discussing these issues with a few close friends and colleagues (also former Veracoders) we decided there had to be a better way to manage Infrastructure As Code (IaC).

Together, we came up with something which works across teams and projects in a generic manner such that all teams can (if they choose to) use the same tools and work-flows to solve their unique problems. This should allow teams to exchange members freely and get up to speed quickly with things like workflow, testing, upgrades, deployments, etc.

At this time, however, it's just me. The Sole-Maintainer of "Seek-and-Deploy". It's not perfect, but it gets the job done in a repeatable and predictable manner!

Lastly, I welcome any and all discussion as well as Merge Requests.

# Architectural Discussions
- [Deployer Architecture](deployer architecture)
- [Terraform Architecture](terraform architecture)
- Individual Application Repository Layout
  - Application Source Code
  - Automated Build Environment
  - Configuration Management Code
  - Infrastructure & Deployment Configuration Code

# HOW-TOs
- [Basic Usage](Basic Usage)
- Deploy from your desktop
- Clean up after a failed pipeline
- Use the deployer in a pipeline
