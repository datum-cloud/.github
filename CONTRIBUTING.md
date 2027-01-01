# Contributing to Datum Cloud

Thank you for your interest in contributing! This guide applies to every repository in the [datum-cloud](https://github.com/datum-cloud) organization, unless a repository has its own `CONTRIBUTING.md`.

By taking part, you agree to follow our [Code of Conduct](https://github.com/datum-cloud/.github/blob/main/CODE_OF_CONDUCT.md). Breaking it can lead to a warning or a ban from our repositories.

## Before you start

Search the repository's open and closed issues and pull requests first. Someone may have already reported the problem, be working on it, or have explained why we chose a different approach.

- **Found an existing issue?** Add what you know, and comment if you'd like to work on it.
- **Have a question?** Ask on [Discord](https://link.datum.net/discord).
- **Have an early idea?** Open an [enhancement issue](https://github.com/datum-cloud/enhancements/issues), or talk it through on Discord first.
- **Found a security vulnerability?** Don't open a public issue. Follow our [security policy](https://github.com/datum-cloud/.github/blob/main/SECURITY.md).

## When to open an issue

**Small fixes don't need an issue.** Open a pull request and say what you changed and why. Small fixes include:

- Typos, broken links, and documentation corrections
- Clearer error messages or code comments
- An obvious bug fix that is a few lines long and doesn't change an API or intended behavior

**For anything bigger, please open an issue first**, or comment on an existing one. This includes new features, API changes, new dependencies, larger refactors, and changes that affect more than one component. Agreeing on the problem and the approach early saves you from building something we can't merge.

If you aren't sure which applies, open the pull request. We won't close a useful change just because it has no issue, but we may ask you to open one so we can discuss the approach.

A good issue describes:

- What is wrong or missing, rather than only the solution you have in mind
- Who it affects, and how
- Steps to reproduce it, if it's a bug

For ideas that span the whole platform, look at the [enhancements](https://github.com/datum-cloud/enhancements/issues) repository, where we plan larger work in the open.

## Make your change

1. Fork the repository and create a branch.
2. Follow the repository's `README.md` and any development docs for setup, tests, and conventions.
3. Keep the pull request to one logical change.
4. Add or update tests and documentation when behavior changes.
5. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, such as `fix:`, `feat:`, or `docs:`.

For how we approach API design, testing, and releases, see [How we build](https://github.com/datum-cloud/.github/blob/main/DEVELOPMENT.md).

## Open a pull request

1. Describe what changed, why, and how you tested it.
2. If there is an issue, link it with `Fixes #123`, or `Refs #123` if the pull request only covers part of it.
3. Sign the Contributor License Agreement if you're prompted to.
4. Respond to review feedback. Every change is reviewed before it merges.

You can use AI tools, but you're responsible for what you submit. Review and test it yourself first.

## Contributor License Agreement

Before we can accept non-trivial contributions, we need you to sign a [Contributor License Agreement (CLA)](https://github.com/datum-cloud/.github/blob/main/CLA.md). Our CLA bot prompts you on your first pull request that needs it.

- **You sign once.** Your agreement covers your future contributions too.
- **You keep your copyright.** The CLA gives us a license to use your contributions.
- **Your work stays open source.** Contributions are released under the repository's license.

The CLA is based on the [Apache Individual Contributor License Agreement v2.2](https://www.apache.org/licenses/icla.pdf).

## Get help

- Chat with us on [Discord](https://link.datum.net/discord).
- Suggest a feature in an [enhancement issue](https://github.com/datum-cloud/enhancements/issues).
- Email [support@datum.net](mailto:support@datum.net).
