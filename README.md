# Assessment

Assessment governs reusable assessment instruments, their controlled delivery and authoritative individual results: examinations, assignments and observed practical assessments, standalone or course-linked.

This repository contains the public contract and declarations only, without implementation or release.

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative in which AI does the principal architecture, development, testing, security assessment and documentation, under human direction. The project owner decides requirements, governance, acceptance and releases. Every contribution meets the same standards, whatever its origin; the method is the *Development protocol* entry in [Resources](RESOURCES.md).

## What the contract provides

- Question banks, versioned instruments and rubrics, with controlled reuse.
- Allocation, eligibility, timed attempts, saved responses and submission.
- Adjustments, invigilation observations and integrity incidents.
- Blind and double marking, moderation, release, finality, correction and appeals.
- Independent acceptance of externally awarded grades.
- A framework-independent TypeScript service, with an optional Nuxt layer for HTTP routes and screens.

It does not decide course completion, award qualifications or issue credentials.

## Using it

A host composes the service once, supplying its database pool and providers for identity, access, time, configuration, policy, audit, privacy and safety screening; course links, files and external evidence need further providers. See [Install](CONTRACT.md#install) and [Host passes](CONTRACT.md#host-passes). Consumers and test doubles need only the [public contract](CONTRACT.md).

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md), [changelog](CHANGELOG.md) and [resources](RESOURCES.md)
- [Licence](LICENSE)
