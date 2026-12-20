# Security policy

## Reporting a vulnerability

Do not open a public issue for a suspected security vulnerability. Use GitHub's
private vulnerability reporting for this repository if enabled, or contact the
Tikloud maintainers privately through the organization.

Include:

- affected component, commit or published site state;
- reproduction steps or a proof of concept;
- potential impact (for example malicious content injection, broken TLS or a
  compromised deployment dependency).

Do not include real credentials, tokens or private user data.

## Scope

This repository currently contains design documentation only. Once the landing
page is implemented, security-sensitive areas include:

- the build and deployment supply chain;
- external link and content integrity;
- avoiding tracking, third-party scripts and unnecessary data collection;
- secure configuration of a custom domain/TLS/hosting;
- if a Rust server variant is chosen, its runtime dependencies and deployment.

See [`docs/hosting.md`](docs/hosting.md) and
[`docs/accessibility-and-performance.md`](docs/accessibility-and-performance.md)
for privacy and performance constraints.

## Supported versions

Before implementation there are no released site versions. After launch,
security fixes apply to the currently deployed site and its source on `main`.
