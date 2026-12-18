# Predator SDK

Predator SDK is a read-only Python library and command-line tool for reviewing signed evidence offline. It helps an integrator answer two questions.

- Did a publisher you trust sign this evidence for the expected recipient and review time?
- Which expected observations changed, went stale or disappeared between assessments?

**Alpha in preparation.** This repository currently contains project documentation. There is no supported SDK download here yet.

## What verification means

The reader checks public JSON records against trust information you supply separately. A valid signature authenticates a claim. It does not prove that a service is healthy or authorize execution, recovery or training.

For example, if a signed assessment omits an expected backup check, the missing observation remains unconfirmed even when the signature is valid.

Native lab archives and private producer formats are outside the public SDK.

## Help and security

Use [SDK issues](https://github.com/AetherAi4/predator-sdk/issues) for non-sensitive questions and documentation corrections. For sensitive concerns, follow the [security policy](SECURITY.md). Use synthetic examples and keep customer evidence and keys private.

Maintained by [Aether AI LLC](https://github.com/AetherAi4). Distributed under the [MIT license](LICENSE).
