# Security policy

This policy applies to every repository in the [Zakath Online](https://github.com/Zakath-Online) organisation unless a repository publishes its own.

## Supported versions

All projects are pre-1.0. Only the latest commit on each repository's `main` branch receives security fixes.

## Reporting a vulnerability

**Please do not report security problems in public issues, discussions or pull requests.**

Use GitHub's private vulnerability reporting on the affected repository:

| Repository | Report privately |
| --- | --- |
| Zakath-Web | <https://github.com/Zakath-Online/Zakath-Web/security/advisories/new> |
| Zakath-Engine | <https://github.com/Zakath-Online/Zakath-Engine/security/advisories/new> |
| Zakath-Integrations | <https://github.com/Zakath-Online/Zakath-Integrations/security/advisories/new> |
| Zakath-Methodologies | <https://github.com/Zakath-Online/Zakath-Methodologies/security/advisories/new> |
| Zakath-Docs | <https://github.com/Zakath-Online/Zakath-Docs/security/advisories/new> |

If you cannot use GitHub, email [security@zakath.online](mailto:security@zakath.online). Please do not include exploit details in unencrypted email beyond what is needed for us to respond; we can arrange a secure channel.

Please include:

- a description of the issue and its impact;
- steps to reproduce, or a proof of concept;
- affected repositories, files, versions or commits;
- any suggested fix.

## What counts as a security issue

- vulnerabilities in code, dependencies, workflows or configuration;
- anything that could expose users' financial inputs or personal data;
- exposed credentials or tokens;
- calculation behaviour that could systematically mislead users about what they owe.

Differences of scholarly opinion are **not** security issues. Raise them through a methodology proposal in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies).

## What to expect

Zakath Online is maintained by volunteers. We aim to acknowledge reports within **7 days**, keep you informed while we investigate, and agree a coordinated disclosure timeline with you. We credit reporters in published advisories unless you ask us not to.

## Safe harbour

We will not pursue action against good-faith research that follows this policy, avoids privacy violations and service disruption, and gives us reasonable time to fix the issue before disclosure.
