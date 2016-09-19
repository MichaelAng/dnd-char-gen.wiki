# GIT

## Git Workflow Pattern
EV uses the "Gitflow" workflow pattern: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
- locally, always create a new feature branch for a new unit of development work
- "develop" is the default branch. Your feature branch will be merged here ONLY AFTER peer review and acceptance of your pull request.
- "master" is only touched when new release candidates are created from the develop branch

## Pull Requests:
- Somebody else on your team should review, test and merge your PR
- PR Format:
    - link to the associated Taiga task in the PR description
    - describe the PR
    - provide local testing steps for colleague to use in reviewing PR

## Branch Naming: 
- feature/task-[taiga-ticket#]/short-description-text
- bug/[taiga-ticket#]/short-description-text
- hotfix/short-description-text
