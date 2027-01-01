# Static Analysis and Security Linters

Tools that read source code, without running it, and point out patterns that often lead to security problems.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## Semgrep

- Official Website: https://semgrep.dev/
- Category: Static Analysis and Security Linters
- Type: Command-line tool
- Pricing: Freemium (the Community Edition command-line tool is free; the hosted platform has paid plans)
- License: LGPL-2.1 for the Community Edition engine; Semgrep-maintained rules use the separate Semgrep Rules License v1.0; the hosted platform is proprietary
- Platforms: Windows (beta), macOS, Linux
- Documentation: https://docs.semgrep.dev/

### Description

Semgrep searches source code for patterns that look like bugs or security problems. Its rules resemble the code they match, so you can read a rule and see why it fired. The engine and the rules have different licenses: the rules that Semgrep maintains are for internal business use only, and vendors may not use them in competing products. Rules from other authors keep their own licenses.

### Key Features

- Supports more than 30 programming languages
- Ready-made rules, plus the option to write your own
- Runs on your computer, in a pre-commit check, or in CI
- Code is analyzed locally and is not uploaded by default

### Best For

Developers who work in several languages and want one scanner with rules they can read and adapt. The Community Edition looks within a single function or file, so it misses problems that spread across files.

### Last Verified

2026-12-26

## Bandit

- Official Website: https://bandit.readthedocs.io/
- Category: Static Analysis and Security Linters
- Type: Command-line tool
- Pricing: Free
- License: Apache-2.0
- Platforms: Windows, macOS, Linux (Python 3.10+)
- Documentation: https://bandit.readthedocs.io/en/latest/

### Description

Bandit checks Python code for common security mistakes, such as a password written in the source or a shell command built in an unsafe way. It reads each file without running it, then lists every finding with the line of code involved. Each finding also shows how serious the issue may be and how confident Bandit is about it.

### Key Features

- Made specifically for Python
- Severity and confidence ratings that help you decide what to read first
- Links from each finding to a page that explains it
- Reports in formats such as text, HTML, JSON, and CSV

### Best For

Python developers who want a first security check on a project they own or have permission to scan, for example before a release. Bandit lists each finding with the line of code involved, so you can read it before you change anything.

### Last Verified

2026-12-26
