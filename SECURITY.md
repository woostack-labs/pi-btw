# Security policy

## Reporting a vulnerability

Report suspected vulnerabilities privately through
[GitHub's vulnerability reporting form](https://github.com/woostack-labs/pi-btw/security/advisories/new).
Do not put vulnerabilities, credentials or sensitive reproduction details in public issues or pull
requests.

Include the affected version, reproduction steps and potential impact. Remove API keys, tokens,
personal data and private repository content from logs and examples.

## Supported versions

Security fixes target the latest published release. Upgrade to it before reporting a problem, when
possible.

## Trust boundaries

[Context and read-only boundary](docs/read-only-boundary.md) covers what a side thread can read and
what is sent to the model provider. [Persistence](docs/persistence.md) covers what is saved.
