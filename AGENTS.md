# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Party is the group-scoped register of real-world people and organisations, their qualified assertions, representation mandates, account links, merge history and rights lifecycle. The approved conceptual design (entry *Party conceptual design* in [RESOURCES.md](RESOURCES.md)) says what and why; [CONTRACT.md](CONTRACT.md) says how to call it. Both are canonical: build from them, not from existing code or earlier discussion. Change the design first where the contract cannot be implemented as written, then the contract, without breaking compatibility 1.

Boundaries:

- A party is not an account, group or tenant. No Party fact, representation result or link grants access.
- Do not take on identity, sign-in, access decisions, profile, verification, registry truth, transaction roles, appointments, payment or screening data, documents or legal interpretation.
- Consume other artefacts only through the ports in CONTRACT.md §3, never their storage or internals, and add no reverse package dependency for a consumer projection.
- Every operation derives its caller from a `PartyContext`, asks Authorisation, and conceals what the caller may not see. Unknown identity, access, time, restriction or audit custody fails closed.
- Never log, publish in events or errors, or commit personal values, secrets or real data. Tests use synthetic data.

Implementation must keep the headless core free of Nuxt and Vue, own only schema `party`, meet the 50-line composition budget, and deliver migrations, `STORAGE-REGISTER.md`, help, `en-GB` messages and the test substitute. Verify against CONTRACT.md §10 and the design's acceptance criteria with real providers; substitute evidence accepts nothing. Keep `capability.json`, `infrastructure-requirements.json`, `toolchain.json`, CONTRACT.md and CHANGELOG.md consistent in one change, and never describe unimplemented behaviour as released. Every consumed contract is a target: claim no operational compatibility until the provider is accepted.
