# Local Setup

## Prerequisites:

- [NodeJS](https://nodejs.org/en) - Version should match the version used in the Docker images
  - [Node Version Manager](https://github.com/nvm-sh/nvm) is the recommended way of managing multiple Node versions.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/) or another suitable IDE.

## Process

*** Include steps here on how to run the application locally for the first time ***

## Docker Containers

*** Include steps here on how to set up the application's containers locally ***

# Submitting Changes

Make all changes in a separate branch on your local. Developers are restricted from committing or merging into the `main` branch without a Pull Request (PR). This process contains the following steps:

1. A developer creates a branch off of the ‘main’ branch in the Github repository
    * The branch should be named with the following standard:
        * `<Jira board abv.>-<Ticket number>: <Summary of change>`
        * ex. DAP-1234: Create Change Password Page
2. The developer adds changes in the form of commits as necessary
3. The commit messages should contain a brief summary of the changes within that commit
    * ex. Removed unused dependency
4. Once the branch meets the criteria of the ticket and changes meet the agreed formatting standards the developer can open a PR for their changes to be reviewed
    * If the developer needs to make more updates to the branch (at any point in the process) the PR should be updated from ‘open’ to ‘draft’
5. The PR Description will contain the following information (a PR template has been added to the repository to make this as easy as possible: [PR template](https://github.com/bcgov/citz-dss-dbumt/blob/main/.github/PULL_REQUEST_TEMPLATE.md))
    1. Summary: List all changes that were made and their desired affect
    2. Link to Jira ticket
    3. Development standard checklist
        * developers must check the standards before requesting a review from a team member
    4. (Optional) Testing instructions
        * The developer includes steps that they have taken to test their own work.
        * The reviewing developer can use this to assess how much of the code has been tested and the extent of testing on the proposed changes
6. The reviewing team member will do the following:
    1. Aim to review any open PRs within 3 working days of when they were opened
    2. Review PR description and ticket requirements
    3. Review proposed changes
7. Any issues? 
    * If there are any unexpected behaviours, formatting errors, ect. the reviewer will open a review and leave their comments in line
    * If there are no issues found the reviewer will approve the PR and leave a comment with the testing that they performed before approving. Then the reviewer will notify the PR creator of the approval
8. Once the PR is approved (and no further changes are required) the PR creator will merge the PR into the main branch of the repository

# Technology to Know

There are a number of tools, technologies, and services used in DBUMT. It's not necessary to be familiar with all of them to be involved, but we have compiled a list of them here to assist with developer onboarding.

These terms are only related to the technology side of DBUMT. For terms related to the business logic, see the [[Glossary|Glossary]] page.

## Tools
- [Docker](https://www.docker.com/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)
- [GitHub Actions](https://github.com/features/actions)
- [OpenShift](https://console.apps.silver.devops.gov.bc.ca/)
- [Visual Studio Code](https://code.visualstudio.com/)

## Technologies
- [MongoDB](https://www.mongodb.com/)
- [ExpressJS](https://expressjs.com/)
- [React](https://react.dev/)
- [React Hook Form](https://react-hook-form.com/)
- [Node Version Manager](https://github.com/nvm-sh/nvm)
- [NodeJS](https://nodejs.org/en)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/)
- [APS Kong Gateway](https://developer.gov.bc.ca/docs/default/component/aps-infra-platform-docs/)

<!---
May use these will verify before adding

- [Zod](https://zod.dev/)
- [Winston](https://github.com/winstonjs/winston)
- [ESLint](https://eslint.org/)
- [Jest](https://jestjs.io/)
- [Keycloak](https://www.keycloak.org/) & [Common Hosted Single Sign-on](https://bcgov.github.io/sso-requests)
- [Material UI](https://mui.com/)
- [NGINX](https://nginx.org/en/)
- [Playwright](https://playwright.dev/)
- [Swagger](https://swagger.io/)
--->
