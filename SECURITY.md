# Security

We take security and the protection of private data extremely seriously. If you believe you have found a vulnerability or other issue which has compromised or could compromise the security of any of our systems or private data managed by our systems, please do not hesitate to contact us using the method outlined below.

## Table of Contents

- [Security](#security)
  - [Table of Contents](#table-of-contents)
  - [Reporting a vulnerability](#reporting-a-vulnerability)
  - [General Security Enquiries](#general-security-enquiries)
  - [Dependency overrides (npm)](#dependency-overrides-npm)
    - [Current overrides](#current-overrides)
    - [Known accepted risks](#known-accepted-risks)
    - [Review policy](#review-policy)

## Reporting a vulnerability

If you believe you have found a security issue in this repository, please report it using GitHub's private vulnerability reporting:

1. [Report a vulnerability](https://github.com/NHSLeadership/nhsblocks/security/advisories/new)
2. Provide details of the issue and steps to reproduce

This creates a private channel for discussion and allows us to coordinate a fix before any public disclosure.

## General Security Enquiries

If you have general enquiries regarding our cybersecurity, please reach out to us at [cybersecurity@nhs.net](mailto:cybersecurity@nhs.net)

## Dependency overrides (npm)

This project uses npm `overrides` to temporarily address security
vulnerabilities reported in build-time dependencies, mainly those
introduced by `@wordpress/scripts`.

These dependencies are used only during local development and build
(building, linting, testing and compiling CSS). They are **not bundled
or shipped** with the WordPress plugin. Running
`npm audit --omit=dev` reports no vulnerabilities.

### Current overrides (as of 2.0.1)

- katex → 0.19.1  
  Reason: Addresses a vulnerability (TODO: advisory ID) in transitive
  development dependencies. Development-only.

- smol-toml → 1.9.1  
  Reason: Addresses a vulnerability (TODO: advisory ID) in transitive
  development dependencies. Development-only.

- js-yaml → 5.4.3  
  Reason: Addresses a vulnerability (TODO: advisory ID) in transitive
  development dependencies. Development-only.

- minimatch → ^11.0.19  
  Reason: Addresses GHSA-g3hv-75wg-m249 (moderate, denial of service via
  globparts amplification), which affects 7.0.0 to 11.0.0. Pulled in by
  `@wordpress/scripts` through `eslint`, `@eslint/config-array`,
  `@typescript-eslint/typescript-estree` and `markdownlint-cli`. The
  override applies to all copies, including older 3.x copies; build and
  linting have been validated with it. Development-only.

- css-what → ^8.1.0  
  Reason: Addresses GHSA-4x64-245j-54h4 (CSS injection through
  re-emitted structural delimiters), GHSA-2xp8-p559-r942 and
  GHSA-9j36-46c5-8qff (stack exhaustion when parsing or serialising
  deeply nested selectors), which affect 3.0.0 to 8.0.x. Pulled in
  through `css-select` by `svgo` (via `postcss-svgo`, which `cssnano`
  uses at build time to generate `style.min.css`) and by
  `@svgr/webpack` in `@wordpress/scripts`. Not shipped with the plugin.

- css-select → ^7.0.0  
  Reason: Addresses the `domutils` advisories GHSA-qx47-vpjg-465w,
  GHSA-42h4-gpjh-8xhf, GHSA-f3vc-4w2g-4762, GHSA-5pwf-qwq7-cwxj,
  GHSA-pvqx-4ghw-x6gp and GHSA-67qx-9g9r-35qr, which affect `domutils`
  up to 4.0.2. `domutils` is only pulled in by `css-select`, and
  `css-select` 5 and 6 (used by `svgo` 3 and 4) require `domutils` 3.x.
  `css-select` 7 uses `domutils` ^4.0.2, which resolves to a fixed
  release. Build-time only; `svgo` output and `style.min.css` have been
  validated as unchanged. Not shipped with the plugin.

css-what 8, css-select 7 and domutils 4 are ESM-only and are loaded by
CommonJS packages through `require()`, so the build needs Node.js
20.19+ or 22.12+.

### Removed overrides (in 2.0.1)

- serialize-javascript: upstream now resolves to a version with no
  known vulnerabilities.
- postcss-selector-parser: no longer pinned. The lockfile resolves to
  7.2.1 and 6.1.6, which both include the fix for GHSA-67xj-gfww-g738
  (quadratic selector parsing, fixed in 7.1.8 and 6.1.6).
- deepmerge: GHSA-gcqx-w48m-w2h4 was withdrawn on 16 November 2026.

### Known accepted risks

- braces (<= 3.0.3) — GHSA-vfj7-8cjw-p6xm / CVE-2026-93687  
  Issue: Stack exhaustion (denial of service) when parsing deeply nested
  brace patterns.  
  Status: No patched version of `braces` has been released, so it cannot
  be resolved with an override or `npm audit fix`. The
  `npm audit fix --force` suggestion downgrades `@wordpress/scripts` to
  an unsupported version and is not used.  
  Exposure: `braces` is present only via `@wordpress/scripts`
  (`fast-glob` → `micromatch` and `webpack-dev-server` → `chokidar`).
  It is a build-time dependency, is not shipped with the plugin, and is
  only exercised by local build tooling. `npm audit --omit=dev`
  reports 0 vulnerabilities.  
  Action: Residual risk accepted. Once a patched `braces` is released,
  add an override and remove this entry.  
  Tracking: [micromatch/braces#70](https://github.com/micromatch/braces/issues/70)

### Review policy

Overrides are reviewed during routine dependency updates and removed
once upstream tooling (e.g. `@wordpress/scripts`) adopts patched
versions natively.

Where possible, overrides are applied only to build-time tooling
dependencies and are validated by running the project's build, linting,
and test processes after installation.

Any remaining npm audit findings are assessed on a case-by-case basis.
Where vulnerabilities exist only within build-time dependencies and
are not included in the distributed plugin package, the project may
accept the residual risk while awaiting upstream remediation.