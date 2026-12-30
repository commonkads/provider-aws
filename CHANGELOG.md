# Changelog

## Table of Contents

- [0.8.0 — 2026-12-30](#080--2026-12-30)
- [0.7.0 — 2026-12-30](#070--2026-12-30)
- [0.6.0 — 2026-12-29](#060--2026-12-29)
- [0.5.0 — 2026-12-02](#050--2026-12-02)
- [0.3.0 — 2026-11-27](#030--2026-11-27)
- [0.1.0 — 2026-11-25](#010--2026-11-25)

---

## [0.8.0] — 2026-12-30

- Updated `@commonkads/engine` dependency to `^0.11.0`
- No provider code changes; the engine's stricter validation (malformed Assessment/Diagnosis verdicts are rejected, task `outputSchema` is enforced) applies to the output these providers return, see the engine changelog

---

## [0.7.0] — 2026-12-30

- Updated `@commonkads/engine` dependency to `^0.8.0`

---

## [0.6.0] — 2026-12-29

- Updated `@commonkads/engine` dependency to `^0.7.0`

---

## [0.5.0] — 2026-12-02

- Updated `@commonkads/engine` dependency to `^0.6.0`

---

## [0.3.0] — 2026-11-27

- Updated `@commonkads/engine` to `^0.4.0`
- Renamed `IInferenceProvider` → `InferenceProvider` and `IFileStore` → `IStorageBackend` to match engine v0.4.0

[Full change log →](docs/specs/features/update-engine/07-changes.md)

---

## [0.1.0] — 2026-11-25

- Initial release as a standalone `@commonkads` package, extracted from the strata monorepo
- Provides `BedrockTextInference` (`IInferenceProvider`), `S3FileStore` (`IFileStore`), and `BedrockKnowledgeStore` (`IKnowledgeStore`) for Amazon Web Services

[Full change log →](docs/specs/features/initial-version/07-changes.md)
