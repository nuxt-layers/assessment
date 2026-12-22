# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Assessment owns assessment instruments, attempts, evidence, marking, results, appeals and external grade admissibility. It does not own curriculum, enrolment, competence, awards, credentials, identity, authorisation, policy custody, workflow, file bytes, screening, search, reporting or evidence custody. A pass is neither completion nor an award.

This repository holds a target contract and declarations. [CONTRACT.md](CONTRACT.md) opens with the status table; keep it accurate and keep lifecycle status there. Change the contract, [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json) and documents together. Resolve a conflict with the Assessment conceptual design (entry in RESOURCES.md) at its source, not by local reinterpretation.

When implementing:

- keep the TypeScript core independent of Nuxt; use `app/`, `server/` and `shared/`, with screens and routes only in the optional layer;
- enforce authority, idempotency, expected revision and the lifecycle tables in the core, so that no transport bypasses them;
- own schema `assessment` and its migrations; commit state, receipt, evidence intent and outbox together;
- take providers only through the declared ports and dependencies; never add a store, policy engine or identity of your own, or an unverified system clock;
- keep answer keys, candidate data and secrets out of client bundles, logs, events and URLs;
- use the shared UI primitives and Theme Manager tokens only;
- demonstrate the contract's verification section, including a minimal host within 50 lines, before claiming behaviour.
