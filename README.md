# Party

`@nuxt-layers/party` is the group-scoped register of the real-world people and organisations that users, groups and organisations deal with, including those without accounts. It records who they are, how reliably that is known and who may act for whom.

This repository contains the contract and declarations only, without implementation or release.

## Capabilities

The target contract covers party records with qualified assertions, stable references and purpose-limited snapshots, representation checks, duplicate review with merge and split, confirmed account links and self-service, registry lookup and import or export, rights and erasure handling, and optional screens. Party grants no access and is not an identity, profile, verification or payment service.

## Integration

When implemented, a host adds the package, composes it once with its providers and, for screens, extends the Nuxt layer. It needs PostgreSQL, qualified time, and the Identity, Authentication, Authorisation, Clock, UUID Generator, Configuration, Error Normalisation, Cryptographic and Audit contracts; other providers are optional. See [Install and Host passes](CONTRACT.md#1-install). The package cannot be installed yet.

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)
