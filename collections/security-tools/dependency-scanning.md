# Dependency and Supply-Chain Scanning

Tools that list the packages your project relies on and report the ones with known vulnerabilities.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## OSV-Scanner

- Official Website: https://google.github.io/osv-scanner/
- Category: Dependency and Supply-Chain Scanning
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Windows, macOS, Linux
- Documentation: https://google.github.io/osv-scanner/

### Description

OSV-Scanner reads the files that record your project's dependencies, such as `package-lock.json` or `go.mod`, and looks up each package in the public OSV.dev vulnerability database. The report tells you which packages have known problems. By default it sends package names, versions, and file hashes to online services, but not your source code. An offline mode checks against a downloaded copy of the database instead.

### Key Features

- Covers many ecosystems, including npm, pip, Maven, Go modules, and Cargo
- Scans project folders and container images
- Can summarize the licenses of your dependencies
- Offline mode after the database has been downloaded

### Best For

Developers who want to know whether the open-source packages in their project have published vulnerabilities. `osv-scanner scan source -r your_project` checks a folder and its subfolders.

### Last Verified

2026-12-26

## Trivy

- Official Website: https://trivy.dev/
- Category: Dependency and Supply-Chain Scanning
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Windows, macOS, Linux, FreeBSD
- Documentation: https://trivy.dev/docs/latest/

### Description

Trivy is one scanner for several kinds of targets: a project folder, a Git repository, a container image, or a Kubernetes cluster. It reports known vulnerabilities in operating system packages and dependencies, and it can also look for risky configuration files, exposed secrets, and software licenses. In March 2026, attackers briefly published malicious Trivy releases, images, and GitHub Action tags. The project removed them and published [a security advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23) listing the affected versions.

### Key Features

- Scans container images as well as project folders
- Checks infrastructure files, such as Terraform, for risky settings
- Lists the packages inside a target as a software bill of materials
- Signed releases that you can verify before installing

### Best For

Developers who ship containers and want one tool to check the image, the dependencies, and the configuration. `trivy fs your_project` is a simple first scan of a local folder.

### Last Verified

2026-12-26
