# My Twenty App

Describe your app in one or two sentences.

## Features

List the top things your app does, for example:

- Feature one
- Feature two
- Feature three

## Getting started

Setup instructions live in [SETUP.md](SETUP.md).

## Publishing

The `Publish` workflow (`.github/workflows/publish.yml`) publishes the app to npm with provenance using [npm trusted publishing](https://docs.npmjs.com/trusted-publishers). To publish:

1. On npmjs.com register this repository as a trusted publisher of your package, pointing at the `publish.yml` workflow.
2. Bump the version in `package.json`, then push a version tag (e.g. `git tag v1.0.0 && git push --tags`) or run the workflow manually from the Actions tab.

Publishing with provenance is also how you prove ownership when claiming your app in a Twenty marketplace.

## Changelog

Notable changes are documented in [CHANGELOG.md](CHANGELOG.md).

## Learn more

- [Twenty Apps documentation](https://docs.twenty.com/developers/extend/apps/getting-started/quick-start)
- [twenty-sdk CLI reference](https://www.npmjs.com/package/twenty-sdk)
- [Discord](https://discord.gg/cx5n4Jzs57)
## GitHub Actions CI

A GitHub Actions CI workflow has been added to automatically validate Pull Requests.

The workflow is located at:

`.github/workflows/ci-improvements.yml`

It runs automatically when a Pull Request is:

- Opened
- Updated with new commits
- Reopened

### CI Steps

The workflow performs:

1. Checkout repository
2. Setup Node.js
3. Install dependencies
4. Run lint
5. Run typecheck
6. Run unit tests
7. Start Twenty test instance
8. Run integration tests
9. Build the application

If any required step fails, the GitHub Actions workflow fails.

### Issues Faced

#### Twenty Docker image issue

Initially, CI failed because:

```text
twentycrm/twenty-app-dev:2.35.1
