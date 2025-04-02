`DRAFT`
## Main Scenarios
### Initial setup
Ask your team lead to provide access to appropriate repositories on GitHub.

We use Node.js version 20, make sure you have appropriate version installed.

Setup [GitHub NPM registry](#github-npm--registry).

Learn how to [run APIHUB locally](#running-apihub-locally)

Learn basic concepts and functionality of APIHUB
- create private workspace
- publish package via portal (e.g. publish [APIHUB Backend API](https://github.com/Netcracker/qubership-apihub-backend/blob/main/docs/api/Public%20Registry%20API.yaml))
- publish several versions of package
- compare packages
- see BWC analysis for the packages

Build components locally (at least [APIHUB UI](https://github.com/Netcracker/qubership-apihub-ui))

Learn how to run APIHUB UI from local sources using [proxy development mode](#using-proxy-development-mode).

Learn how to run Playwright tests on APIHUB Portal (`<TBD>`).

Learn APIHUB Frontend [branching](#branching-strategy) and [versioning](#versioning-strategy) strategy.

Familiarize yourself with the [APIHUB Ticketing Guide](https://github.com/Netcracker/qubership-apihub/blob/main/docs/processes/ticketing-guide.md)

### Working on a feature/bugfix

Create a branch from `develop`, named according to [branching conventions](#branching-strategy). If there are changes required in several dependent components- create branch in each component, according to process described in [Cross-cutting feature development](#cross-cutting-feature-development)

Work on implementation of required functionality/bugfix.

Run unit/screenshot/integration test as described in [Testing](#testing).

Create a Pull Request to `develop`, assign to reviewers.

Make sure, you are following [git messages conventions](#git-messages-conventions) for commits and PRs

Iterate on the code to fix issues raised during review.

## Branching Strategy
We use a classic [Gitflow branching model](https://nvie.com/posts/a-successful-git-branching-model/) with minor variations.

Here are the differences:
- only one release branch named `release` (we do not have several releases happening simultaneously)
- only one hotfix branch named `hotfix` (again, there are no use cases for several hotfixes being prepared simultaneously)
- topic branches could be named either `feature/*` or `bugfix/*`

Regular development and bugfix mainly happens in `develop` and topic branches (i.e. `feature/*` or `bugfix/*`). Make sure you understand flows around those.

## Versioning Strategy
We use [Semantic Versioning](https://semver.org/).

Version for a package in a `main` branch is set to release version (e.g. `2.10.0`)  during release process.

Versions for packages from development branches will have both release part (e.g. `2.10.1`) and [pre-release suffix](https://semver.org/#spec-item-9). Base release part in develop branch is assigned by release manager during release. Pre-release suffix is added automatically by CI process during build.  You do not need to add or modify pre-release suffix in development branches manually.

When package version is published from some branch, it will have corresponding [NPM dist-tag](https://docs.npmjs.com/cli/v11/commands/npm-dist-tag#purpose) assigned automatically. These should be used to specify dependencies between packages in development branches. See details in [Cross-cutting feature development](#cross-cutting-feature-development)

| Branch | Version Example | NPM Dist Tag|
|--|--|--|
|`develop`| `2.10.1-dev.20250317141223` | `dev`|
|`feature/my-feature`|`2.10.1-feature-my-feature.20250317141223`|`feature-my-feature`|
|`release`|`2.10.1-next.20250317141223`|`next`|
|`hotfix`|`2.10.1-hotfix.20250317141223`|`hotfix`|

## git messages conventions
Use [Conventional Commits](https://www.conventionalcommits.org/) conventions for commit messages and PR titles.

## Running APIHUB locally
There's a Docker Compose file that allows to [run APIHUB locally](https://github.com/Netcracker/qubership-apihub/tree/main/docker-compose/apihub-generic) from Docker images. 

Release Docker images are published with tags corresponding to version (e.g. `2.9.0`) or you could use one of Docker image tags for development branches:

| Branch Name | Docker Image Tag |
| ------------- | ------------- |
| `develop`  | `dev`  |
| `feature/my-feature`  | `feature-my-feature`  |
| `release`  | `next`  |

You can always look-up packages available for the repository in the `Packages` section, e.g. here are [APIHUB UI Docker Images](https://github.com/Netcracker/qubership-apihub-ui/pkgs/container/qubership-apihub-ui).

### Using proxy development mode
It is useful to be able to run UI build from sources locally and connect to some APIHUB instance (it could be cloud instance or it could be APIHUB instance spin up on `localhost`). You can test and debug your latest changes without rebuilding the UI Docker image.

Running UI in proxy development mode allows to do just that.
- open `vite.config.ts` file of the package you want to run (e.g. [Portal]((https://github.com/Netcracker/qubership-apihub-ui/blob/main/packages/portal/vite.config.ts)))
- specify the instance you want to connect to in `proxyServer` const (e.g. `http://localhost:8081/)
- run `proxy` NPM script from corresponding (e.g. for [Portal](https://github.com/Netcracker/qubership-apihub-ui/blob/main/packages/portal/package.json))
- open login page in the browser `http://localhost:8081/login` and login using credentials for the instance

## Package manager
All APIHUB Frontend repositories are using NPM as a package manager.
### GitHub NPM  Registry
We use [GitHub NPM Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry) for publishing packages.

GitHub NPM registry requires authentication for installing packages from it. So, create a [Personal Access Token (classic)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) with a `read:packages` scope on a GitHub and specify it in [per-user](https://docs.npmjs.com/cli/v9/configuring-npm/npmrc#per-user-config-file) (or global) `.npmrc` file.
```
//npm.pkg.github.com/:_authToken="<GITHUB_PAT>"
```
### Publishing Packages
All packages should be published by CI processes which are set up for the repositories. 

Do not publish NPM packages manually.

## Testing
APIHUB frontend components could have a unit tests, screenshot tests and E2E tests or combination of thereof.

Make sure existing tests are green and new tests of appropriate type are added before submitting PR.
### Unit testing
We use [Jest](https://jestjs.io/) for unit testing.

Use NPM script `test` to run unit tests. 
### Screenshot testing
Several APIHUB UI components have screenshot (also called snapshot) tests.

These are
- [api-doc-viewer](https://github.com/Netcracker/qubership-apihub-api-doc-viewer)
- [apispec-view](https://github.com/Netcracker/qubership-apihub-apispec-view)
- [class-view](https://github.com/Netcracker/qubership-apihub-class-view)

Use NPM script `screenshot-test:docker` to run screenshot tests locally. 

Note, that you need to setup WSL with Podman Desktop in order to be able to run screenshot tests locally.
### End to end testing
We use Playwright for E2E testing.

E2E tests are run automatically for Pull Requests in [UI](https://github.com/Netcracker/qubership-apihub-ui) repository. If E2E tests failed, you can download reports from run artefacts to understand what went wrong.

You can run E2E tests manually on any APIHUB Docker images available in GitHub Packages repository via workflow in [qubership-apihub](https://github.com/Netcracker/qubership-apihub/actions/workflows/run-e2e-tests.yml) repository.

If you want to run Playwright tests locally on you PC- see instructions in [ui-tests](https://github.com/Netcracker/qubership-apihub-ui-tests).
## Setup WSL with Podman Desktop
`<TBD>`, move from https://github.com/Netcracker/qubership-apihub/issues/36


## Architecture
[APIHUB frontend repositories list](https://github.com/search?q=org%3ANetcracker%20topic%3Aapihub%20topic%3Afrontend&type=repositories)
### Auxiliary components
### API Specification Processing Stack
### API Specification Rendering Stack
### UI
## Cross-cutting feature development
### NPM link
### Specify dependencies
### Publishing to NPM registry
### Update dependencies
## Code Style
## Linting
### APIHUB VSCode extension
## Technical Debt Management
## NPM Scripts
## Storybook
## Code Review Process
## GitHub Workflows
## UI Development
### Shared components