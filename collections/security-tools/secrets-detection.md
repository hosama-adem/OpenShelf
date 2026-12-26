# Secrets Detection

Tools that find passwords, API keys, and tokens that were saved in files or committed to Git by mistake.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## Gitleaks

- Official Website: https://github.com/gitleaks/gitleaks
- Category: Secrets Detection
- Type: Command-line tool
- Pricing: Free
- License: MIT for the command-line tool; the separate Gitleaks-Action for GitHub has its own license
- Platforms: Windows, macOS, Linux
- Documentation: https://github.com/gitleaks/gitleaks#readme

### Description

Gitleaks looks for passwords, API keys, and tokens in your files and in the full history of a Git repository. History matters because a key that was deleted in a later commit can still be read in the older one. The maintainer describes the tool as feature complete, so future releases will contain security patches only.

### Key Features

- Scans Git history, folders, or text piped into it
- Can run as a pre-commit hook, so a secret is caught before it is committed
- Option to hide the secret values in its output
- Baseline file for skipping findings you have already reviewed

### Best For

Anyone about to make a repository public, or who wants to stop keys from being committed. Run `gitleaks git --redact` inside your repository. If it finds a real key, revoke or replace that key first, because deleting it from the file does not make it safe again.

### Last Verified

2026-12-26
