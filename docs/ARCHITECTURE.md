# SWI-ENCRYPTION Architecture

## Responsibility

Provides cryptographic primitives, key lifecycle interfaces, canonical serialization and digests.

## Component scope

Algorithm policy; hashing and MAC interfaces; key metadata; rotation; revocation; test vectors.

## Processing discipline

1. Receive requests with explicit source and correlation identifiers.
2. Validate structure, version, scope and provenance.
3. Reference evidence by stable identifier and digest.
4. Apply only this repository's responsibility.
5. Return typed results with explicit reasons.
6. Preserve requests, decisions and outcomes as separate records.

## Integration rules

- Use versioned interfaces.
- Do not duplicate another repository's source of truth.
- Avoid circular dependencies.
- Preserve UNKNOWN as distinct from FALSE.
- Do not silently upgrade trust or authority.

## Explicit boundary

A hash is not proof of truth. HMAC is not a digital signature. Cryptography does not grant authority.

## Implementation status

Architecture documented. Executable implementation and interoperability tests remain to be built and reviewed.
