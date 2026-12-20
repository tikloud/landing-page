# Security policy

## Reporting a vulnerability

Do not open a public issue for a suspected security vulnerability in the Ti
Kloud landing page. Use GitHub's private vulnerability reporting for this
repository if enabled, or contact the Ti Kloud maintainers privately through
the `tikloud` organization.

Include:

- affected component/commit or published site state;
- reproduction steps or proof of concept;
- potential impact (for example malicious content injection, compromised
  deployment dependency, contact-data exposure or broken TLS/domain security).

Do not include real customer/contact data, credentials or tokens.

## Scope

This repository currently contains design documentation for the Ti Kloud
public landing page. Once implemented, security-sensitive areas include:

- the build/deployment supply chain and domain/TLS/DNS configuration;
- contact/waitlist form handling, spam protection, consent and data retention;
- external link/content integrity and avoiding injected third-party scripts;
- privacy: no analytics/tracking or unnecessary data collection by default.

Hosting/privacy constraints are documented in
[`docs/hosting.md`](docs/hosting.md) and
[`docs/accessibility-and-performance.md`](docs/accessibility-and-performance.md).
Product security goals are in
[`tikloud/tikloud`](https://github.com/tikloud/tikloud/blob/main/docs/security-compliance.md).

## Supported versions

No executable site release exists yet. After launch, fixes apply to the
currently deployed production site and its source on `main`.
