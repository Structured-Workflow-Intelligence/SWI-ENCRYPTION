# SWI-ENCRYPTION

Structured Workflow Intelligence (SWI).

## Purpose

Provides cryptographic primitives, key lifecycle interfaces, canonical serialization and digests.

## Initial component scope

Algorithm policy; hashing and MAC interfaces; key metadata; rotation; revocation; test vectors.

## Authority boundary

A hash is not proof of truth. HMAC is not a digital signature. Cryptography does not grant authority.

## System-wide invariants

- DATA != EVIDENCE != ADMISSION != AUTHORIZATION != ACTION.
- UNKNOWN != FALSE.
- MATCH != PERMIT != EXECUTE.
- TESTED != PROVEN.
- PROVEN != SEALED.
- SEALED != PRODUCTION_AUTHORIZED.
- CI_GREEN != SWI_AUTHORIZED.

## SWI governance roles

- JOE: human verification and authority decisions.
- ALITA: execution preconditions and integrity safeguards.
- KERNEL: controlled state transitions.
- CEK: evidence reconciliation only.
- Commonsense: lessons and memory, without authority.
- Firefly: alerts only.

## Current assurance posture

PROVEN=NOT_ESTABLISHED
SEALED=NO
PRODUCTION_AUTHORIZED=NO
LIVE_SIM_OPERATION=NOT_AUTHORIZED

This repository foundation is documentation, not a completed implementation or production release.
