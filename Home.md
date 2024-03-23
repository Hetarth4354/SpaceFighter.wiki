# Source Control Strategy for SpaceFighter Game

## Introduction
For the development of our SpaceFighter game, a strategic approach to source control is essential to manage code changes, facilitate collaboration, and track progress effectively. Source control, also known as version control, is the practice of tracking and managing changes to software code. After thorough consideration, we have chosen Git as our source control system.

## What is Git?
Git is a free and open-source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. It's a system that records changes to a file or set of files over time so that you can recall specific versions later.

## Detailed Reasons for Choosing Git

### 1. Branching and Merging
One of Git’s most powerful features is its ability to create branches:

- **Feature Branching**: This allows developers to work on new features without affecting the main codebase, enabling a non-linear development process.
- **Isolation**: Each feature, bug fix, or experiment can be developed in isolation and then integrated back into the main branch upon completion.
- **Merge Conflicts Resolution**: Git provides sophisticated tools to resolve merge conflicts, which can arise when integrating changes from different branches.

### 2. Distributed Nature
Git is fundamentally a distributed version control system:

- **Local Repositories**: Each developer works with their own local repository, complete with the entire history of changes.
- **Offline Work**: The distributed nature allows for offline work, with developers only needing to interact with the central repository to fetch or push changes.
- **Redundancy & Backup**: The distributed model provides an inherent backup, as each clone of the repository is a full-fledged backup.

### 3. Community and Ecosystem
The ecosystem around Git is vast and full of resources:

- **Widespread Adoption**: Git is the most widely used version control system in the world, which means there are plenty of tutorials, forums, and third-party tools available.
- **Integration with Tools**: Many integrated development environments (IDEs) and continuous integration/continuous deployment (CI/CD) tools have built-in support for Git.
- **Hosting Services**: Platforms like GitHub, GitLab, and Bitbucket provide remote repositories with graphical interfaces and collaboration features that extend Git's capabilities.
