# DevOps and Infrastructure

Tools for building images, configuring machines, describing infrastructure, and running automation. A hosted cloud account is not the same thing as the open-source tool that talks to it.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## Docker

- Official Website: https://www.docker.com/
- Category: DevOps and Infrastructure
- Type: Desktop application
- Pricing: Freemium (eligible users free; paid subscriptions for other commercial use)
- License: Apache-2.0 for Docker Engine; Docker Desktop is proprietary under the Docker Subscription Service Agreement
- Platforms: Windows, macOS, Linux
- Documentation: https://docs.docker.com/get-started/

### Description

Docker packages software and its dependencies as images and runs them in containers. Docker Engine is open-source under Apache-2.0; Docker Desktop is a separate proprietary application governed by the Docker Subscription Service Agreement. Docker Desktop is free for personal use, education, non-commercial open-source projects, and qualifying small businesses with both fewer than 250 employees and less than US$10 million in annual revenue. Government entities and larger commercial organizations need a paid subscription. Check the [license agreement](https://docs.docker.com/subscription-billing/desktop-license/) for current eligibility; a free Desktop tier does not make Desktop open source.

### Key Features

- Build and run OCI container images
- Docker Engine available as open-source software under Apache-2.0
- Docker Desktop as a proprietary installer with subscription rules
- Compose and related docs for multi-container local setups

### Best For

Developers who need a local container workflow and will check whether their organization must pay for Docker Desktop.

### Last Verified

2026-12-08

## Podman

- Official Website: https://podman.io/
- Category: DevOps and Infrastructure
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Linux, macOS and Windows with a Linux VM, and experimental support for FreeBSD 14.3+
- Documentation: https://docs.podman.io/

### Description

Podman builds and runs OCI containers from the command line. On Linux it can run containers as a regular user without a daemon. On macOS and Windows, the native command-line client talks to a Linux virtual machine managed by `podman machine`.

### Key Features

- Run and build containers from the command line
- Rootless containers on Linux
- Docker-compatible command patterns for common tasks
- Apache-2.0 license for the Podman project

### Best For

Developers who want to build and run containers from a terminal, especially on Linux where Podman can run without root privileges.

### Last Verified

2026-12-11

## Kubernetes

- Official Website: https://kubernetes.io/
- Category: DevOps and Infrastructure
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Linux for clusters; kubectl on Windows, macOS, and Linux
- Documentation: https://kubernetes.io/docs/home/

### Description

Kubernetes runs containerized applications across a cluster and tries to keep the cluster matching a declared spec. Most day-to-day use is `kubectl` plus YAML manifests. The project is Apache-2.0. Managed platforms such as Amazon EKS, Google GKE, and Azure AKS are sold by those vendors under their own terms. The open-source project does not include a cloud bill.

### Key Features

- Declarative deployments, services, and configuration
- kubectl for inspecting and applying cluster state
- A large ecosystem of controllers and add-ons
- Apache-2.0 license for the project

### Best For

Developers operating, or learning to operate, applications that run as a set of containers across more than one machine.

### Last Verified

2026-12-03

--- a/collections/developer-tools/devops-infrastructure.md
+++ b/collections/developer-tools/devops-infrastructure.md
@@
-Description:
-Helm is a package manager for Kubernetes.
+Description:
+Helm is a package manager for Kubernetes that helps you define, install, and upgrade even the most complex Kubernetes application.
@@
-Key Features:
-- Chart packaging
-- Templating
-- Dependency management
-- Release management
-- Rollback
+Key Features:
+- Helm charts
+- Templating
+- Dependency management
+- Release management
+- Rollback
+- Versioning
+- Repository management
@@
-Last Verified: 2023-01-01
+Last Verified: 2026-12-16

- Official Website: https://helm.sh/
- Category: DevOps and Infrastructure
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Windows, macOS, Linux
- Documentation: https://helm.sh/docs/

### Description

Helm installs and upgrades applications on Kubernetes as charts. A chart is a package of manifests plus values you change per environment. Helm talks to a cluster you already have. It does not replace Kubernetes. The project is licensed under Apache-2.0.

### Key Features

- Package Kubernetes manifests as a versioned chart
- Per-environment values files
- Upgrade and rollback of a release
- Apache-2.0 license

### Best For

Developers who deploy the same Kubernetes application to more than one environment and want that package versioned.

### Last Verified

2026-12-03

## Ansible

- Official Website: https://www.ansible.com/
- Category: DevOps and Infrastructure
- Type: Command-line tool
- Pricing: Free for the community package (Red Hat Ansible Automation Platform is a separate paid subscription)
- License: GPL-3.0-or-later for the community package
- Platforms: Linux and macOS as control nodes (Windows only through WSL, not natively); managed machines vary by module
- Documentation: https://docs.ansible.com/projects/ansible/latest/

### Description

Ansible configures machines using YAML playbooks, usually over SSH. The community package developers install from the Ansible project is free software under GPL-3.0-or-later. Red Hat Ansible Automation Platform is a separate commercial product with its own subscription. This entry is the community tool, not that paid platform.

### Key Features

- Agentless configuration over SSH
- YAML-based playbooks for task automation
- Reusable roles and collections
- Idempotent task execution
- GPL-3.0-or-later license for the community package

### Best For


Developers and system administrators who need to configure servers or automate deployments without running permanent background agents on the managed machines.

### Last Verified

2026-12-16r SSH
- Playbooks and roles for repeatable setup
- A large collection of modules
- Community package under GPL-3.0-or-later

### Best For

Developers who need to configure servers or developer machines from a repository of playbooks.

### Last Verified

2026-12-17

## Terraform

- Official Website: https://developer.hashicorp.com/terraform
- Category: DevOps and Infrastructure
- Type: Command-line tool
- Pricing: Free to download and run the CLI; hosted HCP Terraform has separate free and paid plans
- License: Business Source License 1.1 (source-available, not an OSI-approved open-source license)
- Platforms: Windows, macOS, Linux
- Documentation: https://developer.hashicorp.com/terraform/docs

### Description

Terraform describes infrastructure in configuration files and applies that description through a provider such as AWS, Azure, or Google Cloud. Current CLI releases are source-available under the Business Source License 1.1. The license permits most production use but restricts specified competing offerings.

### Key Features

- Declarative configuration for cloud resources
- Plan output before a change is applied
- Providers for major clouds and other APIs

### Best For

Teams that want to keep infrastructure settings in version control and review a plan before changing live resources.

### Last Verified

2026-12-14

## Jenkins

- Official Website: https://www.jenkins.io/
- Category: DevOps and Infrastructure
- Type: Self-hosted application
- Pricing: Free
- License: MIT
- Platforms: Windows, macOS, Linux, wherever a supported Java runtime runs
- Documentation: https://www.jenkins.io/doc/

### Description

Jenkins is a self-hosted automation server for building, testing, and deploying software. Jobs are configured in the web UI or in a Jenkinsfile stored with the code. You run the server yourself. The project is MIT-licensed. It is not a usage-priced CI subscription. Plugins have their own licenses, which you should check before relying on one.

### Key Features

- Pipelines defined in a Jenkinsfile
- A large plugin catalog
- Self-hosted, so the controller runs on your machine or cluster
- MIT license for the Jenkins core project

### Best For

Teams that want CI on infrastructure they control and can spend time operating the controller and its plugins.

### Last Verified

2026-12-03

## lazydocker

- Official Website: https://github.com/jesseduffield/lazydocker
- Category: DevOps and Infrastructure
- Type: Terminal application
- Pricing: Free
- License: MIT
- Platforms: Linux, macOS, Windows
- Documentation: https://github.com/jesseduffield/lazydocker#readme

### Description

lazydocker is a terminal interface for managing Docker containers and Docker Compose services. Instead of typing a separate command to list containers, read logs, or restart a service, you see them all on one screen and act with a keypress. It does not replace Docker. It needs Docker installed and gives you a faster way to control it. The project is MIT-licensed.

### Key Features

- One screen showing the state of your containers and services
- Live logs and resource graphs for each container
- Restart, remove, rebuild, or attach to a container with a keypress
- Prune unused containers, images, and volumes to free disk space

### Best For

Developers who run several containers locally and are tired of switching between many `docker` commands to see what is running and why a service stopped.

### Last Verified

2026-12-11
