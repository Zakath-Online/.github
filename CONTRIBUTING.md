# Contributing to Zakath Online

Thank you for your interest in Zakath Online. This guide applies to every repository in the organisation. Each repository may add its own `CONTRIBUTING.md` with project-specific details.

## Ways to contribute

| You are… | Where to start |
| --- | --- |
| A developer | Issues labelled `good first issue` or `help wanted` in [Zakath-Web](https://github.com/Zakath-Online/Zakath-Web), [Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine) or [Zakath-Integrations](https://github.com/Zakath-Online/Zakath-Integrations) |
| A designer or accessibility tester | Usability and accessibility issues in [Zakath-Web](https://github.com/Zakath-Online/Zakath-Web) |
| A writer or translator | [Zakath-Docs](https://github.com/Zakath-Online/Zakath-Docs) and the learning content in Zakath-Web |
| Someone with Islamic scholarship | Methodology proposals and reviews in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies) |

## Principles we will not compromise

1. **No invented rulings.** Code must never encode a religious ruling that has not been documented and reviewed in Zakath-Methodologies.
2. **No fabricated sources or endorsements.** Cite only sources that exist and can be checked. Never imply that a scholar or institution endorses the project unless they have done so in writing.
3. **Privacy by default.** Do not add analytics, trackers or anything that sends users' financial data off their device without an explicit, reviewed design.
4. **No secrets in the repository.** Use environment variables. Commit only `.env.example` files with empty values.
5. **Transparency.** Users must always be able to see how a result was reached.

## Workflow

1. **Discuss first** for anything non-trivial. Open or comment on an issue so effort is not duplicated.
2. **Fork** the repository and create a branch from `main`, for example `feat/short-description` or `fix/issue-123`.
3. **Make focused changes** with tests. Keep pull requests small and about one thing.
4. **Run the checks.** Code repositories run `pnpm check`. Documentation repositories run markdown lint and link checks in CI.
5. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`.
6. **Open a pull request** against `main` and complete the template. Link the issue it resolves.
7. **Review.** Address feedback by pushing new commits. Do not force-push after review has started.

## Branch protection

`main` is protected in every repository. Changes land only through pull requests, which need passing checks, resolved review threads and an approving review from a code owner (a [maintainer](MAINTAINERS.md)). The approval must come from someone other than the last person to push, and new commits dismiss earlier approvals. Organisation owners are exempt from the review requirement but not from the checks.

## Licensing of contributions

By contributing, you agree that your contributions are licensed under the repository's licence:

- **Code** (Zakath-Engine, Zakath-Web, Zakath-Integrations): [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **Documentation and methodologies** (Zakath-Docs, Zakath-Methodologies, this repository): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Quoted religious texts and third-party material keep their own terms and must be clearly attributed.

## Code of Conduct

Everyone taking part must follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Never report vulnerabilities in public. Follow the [security policy](SECURITY.md).

## Getting help

See [SUPPORT.md](SUPPORT.md).
