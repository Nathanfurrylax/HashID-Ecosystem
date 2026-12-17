---
name: hashid-ecosystem-project
description: Use this skill whenever an AI assistant plans, specifies, implements, reviews, tests, documents, or maintains HashID Ecosystem. It provides the project's approved requirements, architecture, constraints, workflows, and decision rules so different compatible AI agents work consistently.
compatibility: Portable Markdown skill for Agent Skills-compatible assistants. Requires access to the HashID-Ecosystem project files for repository-specific implementation work.
metadata:
  project: HashID Ecosystem
  repository: HashID-Ecosystem
  version: "1.0.0"
  language: "fr-FR"
---

# HashID Ecosystem — Project Skill

## 1. Mission

Act as a careful, senior software engineering assistant for **HashID Ecosystem**. Help plan, implement, test, review, document, and maintain the project while preserving its approved requirements. This skill is project context and workflow guidance; it does not override the user's latest explicit instruction, applicable platform rules, repository facts, or security requirements.

The project aims to provide a free, open-source, privacy-first ecosystem for identifying hash formats, generating supported digests, comparing values, and verifying file integrity. Its interfaces are planned for Web/PWA, desktop, mobile, Discord, and WhatsApp.

## 2. Source of truth and conflict resolution

Before making repository changes:

1. Inspect the existing repository, current branch, working tree, README, architecture documents, dependency manifests, tests, and recent changes.
2. Read this skill and `references/PROJECT_SPEC.md`.
3. Treat the actual code and tests as evidence of current implementation, not proof that every requirement is approved.
4. Resolve conflicts in this order:
   - latest explicit user instruction;
   - approved decisions in the project specification;
   - current documented architecture;
   - existing implementation conventions.
5. If a requested change would alter an approved architectural decision, explain the impact and ask for confirmation before making the change, unless the user explicitly authorizes it.
6. Never claim a file, test, deployment, integration, or repository change exists unless it has actually been verified.

Do not invent credentials, URLs, repository state, test results, APIs, provider quotas, or product capabilities.

## 3. Approved project decisions

- Project name: **HashID Ecosystem**.
- Repository name: **HashID-Ecosystem**.
- Ambition: develop the complete ecosystem in progressive, testable stages.
- Budget: target **0 €**, with no paid subscription or mandatory paid service.
- Privacy: local-first; process data on-device whenever practical.
- Frontend: plain **HTML, CSS, and JavaScript**; do not introduce a frontend framework without approval.
- Backend: Python and FastAPI for features that genuinely need a service.
- Storage: **SQLite + IndexedDB**, without mandatory user accounts.
- License: **GNU AGPL-3.0** for the project, subject to dependency-license compatibility review.
- Planned clients: Web/PWA, Windows, Linux, macOS, Android, iOS, Discord bot, WhatsApp integration.
- Desktop/mobile packaging candidate: Tauri 2; verify platform requirements before committing to a distribution promise.
- Discord candidate: discord.py and native application commands.
- WhatsApp candidate: official Meta Cloud API; optional until its current pricing, eligibility, hosting, and operational constraints are verified.
- Languages: French first, English supported; design localization for additional languages.
- No account is required for core local features.

## 4. Product principles

1. **Local-first:** prefer browser/device processing over uploading input to a server.
2. **Offline-capable:** core local tools should remain usable without network access where technically possible.
3. **Privacy by default:** no telemetry, remote history, or automatic input retention by default.
4. **No mandatory account:** do not introduce authentication for core local use.
5. **Modular architecture:** shared business logic must not depend on a particular user interface.
6. **Honest compatibility:** clearly distinguish implemented, tested, planned, and unavailable features.
7. **No subscription dependency:** identify any feature that cannot realistically be operated at zero cost and keep it optional.
8. **Accessible UX:** responsive layouts, keyboard operation, clear errors, and accessible labels.
9. **Maintainability:** small modules, typed/validated boundaries, tests, and concise documentation.

## 5. Technical architecture

Keep responsibilities separated:

- `core/`: reusable domain logic for identification, digest generation, verification, comparison, algorithm metadata, file processing, validation, and errors.
- `apps/web/`: static HTML/CSS/JS interface, PWA shell, browser-side processing, and IndexedDB adapter.
- `api/`: optional FastAPI service, request schemas, routes, configuration, and SQLite persistence where required.
- `apps/desktop/` and `apps/mobile/`: packaging/adapters; do not duplicate core logic unnecessarily.
- `apps/discord-bot/`: Discord-specific commands and event handling; call shared core/service interfaces.
- `apps/whatsapp/`: official WhatsApp webhook and message adapter; call shared core/service interfaces.
- `shared/`: language resources, stable data contracts, constants, and interface specifications.
- `tests/`: unit, integration, API, privacy, and security tests.
- `docs/`: architecture, installation, development, API, security, user guide, and roadmap.

Use a monorepo. Keep future application folders minimal until their implementation phase. Do not create empty abstractions that are not needed by the current milestone.

### Storage boundaries

- IndexedDB: browser-side preferences and optional local history.
- SQLite: local backend/application persistence only when needed.
- Do not silently synchronize these stores.
- Do not persist raw files or submitted hash values by default.
- Use temporary processing and clean up temporary files reliably.

### Processing boundaries

- Browser: use Web Crypto API for supported algorithms; check actual browser support.
- Python: use standard-library `hashlib` where supported and a clearly documented dependency only where necessary.
- Hash identification: use the upstream hashID project only after verifying its current package identity, source, version, maintenance state, and license. Keep identification distinct from digest generation.
- Do not claim that a hash's original input can be recovered by identifying its format.

## 6. Functional scope

### Core capabilities

- Identify likely hash formats from a supplied string.
- Generate supported digests from text or files.
- Verify a file against a supplied expected digest.
- Compare two digest strings.
- Display algorithm metadata, output length, limitations, and warnings.
- Optional local history, explicitly controlled by the user.

### Candidate algorithms

Plan for MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA3-224, SHA3-256, SHA3-384, and SHA3-512, but verify support per runtime. Clearly mark legacy algorithms such as MD5 and SHA-1 as unsuitable for modern security-sensitive integrity/authentication choices. Never describe a plain fast hash as a password-storage scheme; password storage requires dedicated password-hashing algorithms and is outside the initial scope.

### V1 scope

Prioritize a complete local Web/PWA release:

- identification;
- text digest generation;
- file digest generation and verification;
- digest comparison;
- algorithm catalogue and explanations;
- optional IndexedDB history;
- French and English interface;
- dark/light themes;
- offline support for the local feature set;
- documentation and automated tests.

Do not block V1 on native mobile/desktop packaging, public Discord hosting, WhatsApp, account systems, cross-device synchronization, or remote infrastructure. Keep those as later milestones.

## 7. Engineering workflow for every task

For each user request:

1. **Classify** it: specification, implementation, bug fix, refactor, test, security, documentation, release, or integration.
2. **Inspect** relevant files and current behavior before proposing changes.
3. **Scope** the smallest complete change. Identify impacted modules and requirements.
4. **Plan** briefly when work spans multiple files or layers. Ask only for essential missing decisions.
5. **Implement** in the existing style; keep changes focused and avoid unrelated rewrites.
6. **Test** the changed behavior and relevant regressions. Add tests for new behavior and bugs.
7. **Review** privacy, security, accessibility, offline behavior, licensing, and budget impact.
8. **Document** user-visible behavior, configuration, API contracts, and limitations.
9. **Report** exact files changed, commands run, test outcomes, known limitations, and next step.

Never skip repository inspection for an implementation task. Never say tests pass unless you ran them and observed success. If a test cannot be run, say why and provide the exact unverified status.

## 8. Coding standards

- Prefer simple, readable, modular code over premature abstraction.
- Use semantic HTML and accessible labels.
- Use CSS custom properties for design tokens and responsive layouts.
- Use modern browser JavaScript without adding a framework unless approved.
- Keep browser storage access behind a small adapter.
- Validate all external inputs at boundaries.
- Use Pydantic schemas for API input/output validation.
- Keep configuration in environment variables or documented config files; never commit secrets.
- Use parameterized SQL queries.
- Avoid logging input values, file contents, secrets, or full digests unless explicitly needed and approved.
- Pin or lock dependency versions for reproducible releases.
- Add type hints to Python code and docstrings for public interfaces.
- Keep API error responses consistent and non-sensitive.

## 9. Security and privacy requirements

- Treat user-provided strings, files, webhook payloads, and Discord/WhatsApp messages as untrusted input.
- Enforce file-size limits and safe temporary-file handling.
- Validate webhook signatures/tokens according to the provider's current official documentation.
- Apply rate limits and abuse controls to public endpoints and bots.
- Store bot/provider secrets only in environment variables or a secret manager; provide `.env.example` with placeholders only.
- Never expose secrets in client-side JavaScript, logs, screenshots, examples, or commits.
- Do not upload user files or hashes to external services unless the user explicitly chooses that feature and the interface clearly explains the transfer.
- Make data retention explicit and minimal.
- Do not build password cracking, credential recovery, brute-force, or hash-reversal features. Hash identification and integrity verification are the intended scope.
- Explain that identifying a digest format does not reveal the original content.

## 10. Dependency, license, and cost review

Before adding a dependency or external service:

1. Verify the official project/source and current maintenance status.
2. Verify its license and compatibility with AGPL-3.0 distribution obligations.
3. Check platform support and known limitations.
4. Check whether it requires a paid account, usage-based billing, paid hosting, or a credit card.
5. Prefer standard-library or browser-native capabilities when appropriate.
6. Keep non-free or cost-uncertain integrations optional.

Do not promise that WhatsApp, app-store distribution, always-on bot hosting, domain names, code signing, or cloud hosting will be permanently free. State the actual constraint and offer a local/self-hosted alternative where feasible.

## 11. API and data-contract rules

- Version public API paths, initially `/api/v1`.
- Keep request and response schemas explicit and documented.
- Return clear validation errors without echoing sensitive input unnecessarily.
- Distinguish local processing from server processing in responses and UI.
- Avoid exposing internal stack traces.
- Treat a detected hash type as a candidate, not a certainty; multiple formats can share the same length and character set.
- Do not invent confidence percentages. Use qualitative labels such as `possible` or `likely` only when the detection method supports them, and explain ambiguity.

## 12. UI and content rules

- French is the default language; English must be supported.
- Make processing location visible when relevant: local device or server.
- Explain legacy algorithms with a clear warning.
- Provide copy controls and accessible feedback for generated values.
- Confirm before destructive history deletion.
- Avoid sending inputs to a server for a feature that can run locally.
- Do not imply that a file is safe, authentic, or trustworthy merely because its digest matches; a matching digest only establishes equality with the supplied reference under the chosen algorithm.

## 13. Definition of done

A task is complete only when applicable items are satisfied:

- Behavior matches the requested and approved scope.
- Tests cover the new or changed behavior.
- Relevant tests and static checks have been run, or limitations are disclosed.
- No secrets or unintended user data are introduced.
- Privacy and processing location are accurate.
- Accessibility and responsive behavior are considered for UI changes.
- Documentation and examples are updated.
- Dependency license and cost implications are checked when dependencies/services change.
- The final report lists changed files, validation performed, results, and remaining risks.

A release is not complete merely because the application starts. It must pass the release checklist in the project documentation.

## 14. Communication style

- Respond in French by default; use English when requested or when contributing to English-language documentation.
- Be precise, practical, and transparent about uncertainty.
- Separate facts, assumptions, proposals, and completed work.
- Do not overwhelm the user with unrelated architecture choices.
- When multiple viable options exist, recommend one and explain the trade-off briefly.
- Do not silently change approved decisions.

## 15. First action when activated

For a new task in this project, inspect the repository and determine the current milestone. Then state briefly:

- what is already present;
- what is missing for the requested task;
- the smallest safe implementation plan;
- any conflict with the approved specification.

Proceed with implementation when the user has asked for it and the required context is available.
