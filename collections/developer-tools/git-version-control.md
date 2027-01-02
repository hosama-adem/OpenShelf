# Git and Version Control

The version-control system itself, and clients that sit on top of it.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## Git

- Official Website: https://git-scm.com/
- Category: Git and Version Control
- Type: Command-line tool
- Pricing: Free
- License: GPL-2.0-only
- Platforms: Windows, macOS, Linux
- Documentation: https://git-scm.com/doc

### Description

Git records changes to a project, branches that work, and shares it with other copies of the repository. Hosting sites such as GitHub and GitLab store Git repositories, but they are not Git itself. The Git project is licensed under GPL-2.0-only. A hosting service has its own terms on top of that.

### Key Features

- Local history, branches, and commits without a network connection
- The common base underneath most desktop Git apps
- Distributed clones, so each contributor has a full copy
- Official command-line tools and documentation

### Best For

Solo developers can use Git to save a working version before trying a change and return to it if something breaks. Teams can work on separate branches and merge their changes when they’re ready.

### Last Verified

2026-12-03

## GitHub CLI

- Official Website: https://cli.github.com/
- Category: Git and Version Control
- Type: Command-line tool
- Pricing: Free
- License: MIT
- Platforms: Windows, macOS, Linux
- Documentation: https://cli.github.com/manual/

### Description

GitHub CLI, the `gh` command, works with GitHub pull requests, issues, and releases from the terminal. It authenticates to a GitHub account and calls GitHub's API. The command-line program is MIT-licensed. Using it still means accepting GitHub's service terms. It does not replace the `git` command for commits and branches.

### Key Features

- Create and review pull requests from the terminal
- Browse issues and checks without leaving the shell
- Authenticated access to GitHub's API
- MIT-licensed client for a hosted service

### Best For

If you already use GitHub in a browser, try `gh pr list` in your project folder to see open pull requests right in the terminal. Keep using `git` to create branches and commit changes.

### Last Verified

2026-12-03

## GitHub Desktop

- Official Website: https://desktop.github.com/
- Category: Git and Version Control
- Type: Desktop application
- Pricing: Free
- License: MIT
- Platforms: Windows, macOS
- Documentation: https://docs.github.com/en/desktop

### Description

GitHub Desktop is a graphical client for cloning, committing, branching, and opening pull requests. It is maintained by GitHub and licensed under the MIT license. There is no fee for the application. It is a Windows and macOS app. Linux users typically use another client or the command line.

### Key Features

- Visual diff and commit flow
- Branch switching without writing the Git commands
- Pull request creation for GitHub repositories
- MIT-licensed and free of charge

### Best For

People on Windows or macOS who want a visual Git app for reviewing changes, switching branches, and opening GitHub pull requests without using the command line. It is free and MIT-licensed, though Linux users will need another client.

### Last Verified

2026-12-03

## lazygit

- Official Website: https://github.com/jesseduffield/lazygit
- Category: Git and Version Control
- Type: Terminal application
- Pricing: Free
- License: MIT
- Platforms: Windows, macOS, Linux
- Documentation: https://github.com/jesseduffield/lazygit/blob/master/README.md

### Description

lazygit is a terminal interface for staging lines, switching branches, and inspecting history. It runs on top of an installed Git binary rather than replacing it. The project's home is its GitHub repository, and the license is MIT. Keyboard-driven panels cover the tasks people otherwise do with several Git commands.

### Key Features

- Stage and unstage individual lines
- Branch, stash, and history views in one screen
- Works wherever you have a terminal and Git
- MIT-licensed terminal interface

### Best For

Developers who want a simpler way to use Git in the terminal. lazygit shows changed files and lets you stage, commit, and push with a keyboard-driven menu instead of remembering many commands.

### Last Verified

2026-12-03

## Sourcetree

- Official Website: https://www.sourcetreeapp.com/
- Category: Git and Version Control
- Type: Desktop application
- Pricing: Free
- License: Proprietary
- Platforms: Windows, macOS
- Documentation: https://confluence.atlassian.com/get-started-with-sourcetree

### Description

Sourcetree is Atlassian's free graphical client for Git repositories. It shows history, branches, and diffs, and it can talk to Bitbucket and other Git hosts. The download does not require a license fee. The application is proprietary. Free of charge is not an open-source license.

### Key Features

- Graphical history and branch graph
- Staging and committing without the command line
- Works with common Git hosting services
- No-cost download under Atlassian's proprietary terms

### Best For

People on Windows or macOS who want to see branches, history, and changes in a visual app, and stage and commit with clicks instead of typing Git commands. It is free to download, but the app itself is not open source.

### Last Verified

2026-12-03

## tig

- Official Website: https://jonas.github.io/tig/
- Category: Git and Version Control
- Type: Terminal application
- Pricing: Free
- License: GPL-2.0-only
- Platforms: macOS, Linux, and other Unix-like systems
- Documentation: https://jonas.github.io/tig/

### Description

tig is a text-mode interface for browsing Git history and diffs. It is useful when you want `git log` to be easier to move through without leaving the terminal. The program is licensed under GPL-2.0-only. It is a viewer and helper on top of Git, not a second version-control system.

### Key Features

- Pager-style views of log, diff, and blame
- Keyboard navigation of a repository's history
- Runs in a terminal over SSH
- GPL-2.0-only licensed companion to Git

### Best For

People working in a terminal who want to scroll through past commits, inspect code changes, and see who edited each line using keyboard navigation instead of typing long `git log` commands. Works best if you already use Git in the terminal and want a focused history viewer rather than a full Git client.

### Last Verified

2026-12-03

## GitKraken Client

- Official Website: https://www.gitkraken.com/
- Category: Git and Version Control
- Type: Desktop application
- Pricing: Freemium
- License: Proprietary
- Platforms: Windows, macOS, Linux
- Documentation: https://help.gitkraken.com/

### Description

GitKraken Client is a proprietary graphical Git client with a visual commit graph, a merge conflict editor, and integrations for Git hosts. A free plan is available for some users, and paid plans unlock more features. The free plan is a pricing tier. It is not an open-source license.

### Key Features

- Visual commit graph across branches
- Merge conflict editor
- Integrations with Git hosting services
- Free and paid plans under a proprietary license

### Best For

Developers who want a polished graphical Git client on Windows, macOS, and Linux, and who may pay for the team features.

### Last Verified

2026-12-03
