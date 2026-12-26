# Security Tools

Free and open-source tools that help you find and fix security problems in your own code and dependencies.

This collection is written for beginners. You do not need to be a security specialist to use it.

It lists tools and their official documentation only. Exploit guides, attack walkthroughs, and offensive tooling are out of scope. Scan only code and systems that you own or have permission to test.

Each category file uses the [resource template](../../templates/resource-template.md). Product names are trademarks of their owners. A listing is not an endorsement, and OpenShelf does not own the tools.

**Important:** A clean scan does not prove that a project is secure. Each tool finds only the kinds of problems it knows about, and some findings are false alarms. Read a finding before you change code.

## Categories

| Category | What it means | File |
| --- | --- | --- |
| Static Analysis and Security Linters | Check your source code for risky patterns without running it | [static-analysis.md](static-analysis.md) |
| Dependency and Supply-Chain Scanning | Find known vulnerabilities in the packages you use | [dependency-scanning.md](dependency-scanning.md) |
| Secrets Detection | Find passwords and keys left in files or Git history | [secrets-detection.md](secrets-detection.md) |

## How to contribute

Use the [Suggest a tool](https://github.com/hosama-adem/OpenShelf/issues/new?template=suggest-tool.yml) form, or open a pull request. Start small. One clear entry is better than many rushed ones.
