# HashID Ecosystem — Approved Project Brief

## Identity
- Product: HashID Ecosystem
- Repository: HashID-Ecosystem
- Project type: open-source, modular, local-first hash utility ecosystem
- License: GNU AGPL-3.0
- Target budget: 0 €, no subscription
- Accounts: none required for core features
- Default language: French; English also supported

## Approved stack
- Frontend: plain HTML, CSS, JavaScript
- Backend: Python + FastAPI where a service is required
- Storage: SQLite + IndexedDB, with separate responsibilities
- Hash engine: evaluate upstream hashID for identification; use runtime-native digest implementations for generation where appropriate
- Desktop/mobile packaging: Tauri 2 candidate
- Discord: discord.py candidate
- WhatsApp: official Meta Cloud API, optional and subject to current cost/hosting constraints

## Product surfaces
1. Web application / PWA
2. Desktop application: Windows, Linux, macOS
3. Mobile application: Android, iOS
4. Discord bot
5. WhatsApp integration

## Privacy requirements
- Local processing preferred
- No telemetry by default
- No remote history by default
- No automatic upload of files or hash inputs
- Temporary file processing and cleanup
- Offline operation for core local features

## Functional scope
- Identify likely hash formats
- Generate supported digests from text and files
- Verify file integrity against an expected digest
- Compare two digest strings
- Explain algorithms and limitations
- Optional local history

## V1 release boundary
V1 should be a complete local Web/PWA product. Native packaging, Discord, WhatsApp, remote hosting, accounts, and synchronization are later milestones and must not block V1.

## Candidate digest algorithms
MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA3-224, SHA3-256, SHA3-384, SHA3-512. Verify support for each runtime. Mark MD5 and SHA-1 as legacy and unsuitable for modern security-sensitive use. Do not add password cracking or hash reversal.

## Architecture boundaries
- `core/`: reusable domain logic
- `apps/web/`: browser UI, PWA, IndexedDB
- `api/`: optional FastAPI service and SQLite
- `apps/desktop/`, `apps/mobile/`: platform adapters and packaging
- `apps/discord-bot/`: Discord adapter
- `apps/whatsapp/`: WhatsApp webhook/message adapter
- `shared/`: schemas, constants, translations
- `tests/`: unit, integration, API, privacy, security
- `docs/`: architecture, installation, development, API, security, user guide, roadmap

## Cost caveats
Do not claim that cloud hosting, always-on bots, WhatsApp API, app-store distribution, domain names, or code signing are permanently free. Keep cost-uncertain integrations optional and preserve local/self-hosted use.

## Key correctness caveats
- Hashing is not encryption.
- Identifying a hash format does not recover the original input.
- Several algorithms can share the same length and character set; identification results are candidates, not proof.
- A matching digest verifies equality against the supplied reference under that algorithm; it does not prove a file is safe or trustworthy.
- Browser Web Crypto support differs from Python `hashlib`; test and document per runtime.
