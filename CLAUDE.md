# Project context

This repository is a draft RFC proposing `navigator.consent`, a browser API for interoperability between Consent Management Platforms (CMPs) and Privacy Assistant browser extensions. It is exploratory, not production code. No backward compatibility or deprecation concerns apply.

The human decides product direction, design choices, and policy positioning. The LLM implements within approved scope.

# Key files

- `rfc.md` — the normative specification. Source of truth for API surface, types, and behavior.
- `decisions.md` — index of all design decisions and open topics. Each entry is marked `decided` or `open` and links to its full record in `decisions/`. Check here before proposing changes to settled topics.
- `shim/navigator-consent-shim.js` — working polyfill that implements the API. Must stay aligned with `rfc.md`.
- `shim/navigator-consent-shim.d.ts` — TypeScript types. Must stay aligned with `rfc.md` common types.
- `schemas/` — JSON Schema files (draft 2020-12). Must stay aligned with `rfc.md` type definitions.

# Artifact alignment

When modifying the API surface (methods, types, enums, fields), these files must stay consistent:
1. `rfc.md` (normative spec)
2. `shim/navigator-consent-shim.js` (implementation)
3. `shim/navigator-consent-shim.d.ts` (TypeScript types)
4. `schemas/*.schema.json` (JSON Schemas)

The companion documentation website lives in a separate repository: https://github.com/navigatorconsent/website (references this repo as a submodule). Integration guides and the RFC rendering pipeline live there.

# Terminology

- **CMP**: Consent Management Platform (runs in DOM context, page scripts)
- **Privacy Assistant**: browser extension (runs in extension context)
- **DOM context**: page scripts that can register but cannot read metadata
- **Extension context**: extension scripts that can read metadata but cannot register
- **Provenance**: runtime-derived attribution (`user` > `cmp`/`privacy_assistant`), not caller-supplied

# Architecture essentials

- The API lives at `navigator.consent`.
- Methods are split by permission boundary: some DOM-only, some extension-only, some shared (see RFC Section 5.3).
- Conflict resolution uses provenance precedence: `user` wins over `cmp` and `privacy_assistant`. Between `cmp` and `privacy_assistant`, last-write-wins.
- Open registration model, no allow-lists or attestation gates.
- CMP owns consent scope, persistence, and compliance. The API is a coordination layer only.

# Conventions

- Use sub-agents to minimize context exhaustion.
- Fetch up-to-date sources on the internet using WebSearch or WebFetch when needed.
- Don't make design decisions without asking the user first. If a topic changes architecture, trust model, compliance semantics, or user-impact defaults, stop and ask for an explicit decision before proceeding.
- No tests unless instructed. No extra abstractions beyond what's requested.
- `decisions.md` is the canonical place for open design questions. Add new topics there (an index entry plus a `decisions/d-NNN.md` record) rather than making assumptions.
- Em dashes are lazy writing. Use colons, commas, parenthesis, new sentences instead.
