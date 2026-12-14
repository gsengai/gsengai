# Roadmap

This project provides the technical marking and logging layer that supports compliance with EU AI Act Article 50 and California SB 942. It does not make you compliant and is not legal advice.

The roadmap below is a set of directions, not dated commitments. Priorities shift with what people actually need, so the best signal is an issue describing your use case.

## Maintenance status

Since December 2026 the project is in low-maintenance mode (ADR-0044). What continues: security fixes, dependency updates that keep `main` green, and keeping the tested Node versions supported. What waits: new features, including everything under "Near-term" and "Under consideration" below, and optional major upgrades.

Deferred upkeep, in the order it is due:

- **CI on Node 24 / 26** before Node 22 reaches end of life (April 2027). The four gates already pass locally on Node 24.24.0 and 26.15.0; what remains is moving the CI matrix without renaming the required checks.
- **tsup 9**, to clear a low-severity `esbuild` advisory that concerns esbuild's development server on Windows, which this project does not use.
- **`@contentauth/c2pa-node` 0.12.x** (with `@contentauth/c2pa-types` 0.8) and **c2patool 0.27.23**. The pinned 0.9.10 and 0.27.22 keep working; an upgrade needs the settings re-check and backend-equivalence check described in AGENTS.md, so it is done deliberately rather than as a routine update.

## Available today (v0.4)

- Append-only, hash-chained evidence store (SQLite) with JSONL, CSV, and Markdown audit-report exports, and the `gsengai-audit` CLI.
- Text output logging and fingerprinting through wrappers for the OpenAI (`openai` 6 and 7), Anthropic (`@anthropic-ai/sdk` 0.39 and later, including 1.x), and Vercel AI (`ai` 7) SDKs. The model response is returned unmodified; fail-open by default.
- C2PA signing for PNG and JPEG, preserving any existing manifest as a chained ingredient. Cross-platform: the native `@contentauth/c2pa-node` binary on macOS, Linux, and Windows, with an automatic `c2patool` fallback where it can't load.
- Signing-certificate traceability: every signed image's evidence record carries the signing certificate's fingerprint, `readManifest` reports whether a manifest was signed with the bundled development certificate, and those certificates are used only on explicit opt-in.
- A disclosure UI kit (React and plain HTML) with the official EU transparency icons in English, German, and French.

## Near-term

- A public hosted version of the interactive demo (it runs locally today).

## Under consideration

Nothing here is promised or scheduled.

- Back-compatibility for older Vercel AI SDK majors (`ai@5`, `ai@6`).
- C2PA manifests for audio and video, building on the existing image support.
- An optional HTTP detection endpoint over the existing `findByOutputHash` / `findByText` lookups.
- Wider integration coverage: LangChain and LlamaIndex callbacks, a Python SDK, and an MCP server exposing mark/verify operations.
- Similarity matching (shingle / MinHash) so lightly edited text can still be traced to a logged output.
- Optional encrypted raw-content capture, off by default, for teams whose own policies require retaining content.
- Additional disclosure-kit localizations beyond English, German, and French.
- A gateway / reverse-proxy mode for logging without code changes.
- Signing with keys held in a KMS or HSM, rather than read from files, for production key handling.
- A shared evidence-store mode, or additional storage backends, for deployments that run across several instances (the default store is a single-writer SQLite file).
- Optional trusted timestamping (RFC 3161) or external anchoring, to strengthen the evidence chain beyond detecting casual and accidental tampering.

## Not planned

To keep the project honest about what it is:

- Making you "compliant," or any form of legal advice or certification. Compliance depends on your system, deployment, and processes.
- Imperceptible watermarking of text. Robust text watermarking is not a solved problem; this project implements the logging and fingerprinting fallback instead.
- Detecting third-party AI content. The tools mark and log what you generate.
- Preventing downstream metadata stripping. Manifests can be removed by re-encoding, screenshots, or platform re-uploads, which is exactly why the logging layer exists.
