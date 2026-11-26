# Preview: What's new in version 1.85 (beta)

*🇩🇪 [Deutsch](Vorschau-1.85-Beta) · 🇬🇧 English · 🇫🇷 [Français](Preview-1.85-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.85-Beta-nl) · 🇭🇺 [Magyar](Preview-1.85-Beta-hu) · 🇪🇪 [Eesti](Preview-1.85-Beta-et)*

> **Status: 26 November 2026 — development build `1.85.0-beta.13`. Not released yet.**
> This page describes features in beta development. They are **not available in the published
> Docker image or in any release**, and there is **no release date**. Scope, names and behaviour
> may change before the release. For production use, the published version applies (see [Docker](Docker-en)).

With 1.85, ISMS Builder grows from an ISMS tool into a **GRC platform** (governance, risk and
compliance): it connects to the systems around it, writes a tamper-evident audit trail and ships
further control catalogues with cross-references between frameworks.

## Sign-in: single sign-on and LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex and others): Authorization
  Code Flow with PKCE, state and nonce. Accounts are created at the first sign-in; role and
  functions (CISO, DPO …) come from groups and are updated at every sign-in. Optional logout at
  the identity provider.
- **LDAP / Active Directory** on the normal login page. TLS is mandatory (ldaps:// or StartTLS,
  certificate verification always on, own CA possible). Passwords are never stored.
- Local accounts are never taken over. "Hide local login" is only possible after a successful
  test of the source; there is a command-line emergency tool.

## Automation: API tokens and webhooks

- **API tokens** for n8n, Make, Node-RED or your own scripts: rights per module, mandatory expiry
  (at most one year), optional IP list, revocation, rate limit. Administration, users, settings,
  export, SSO/LDAP and 2FA are never reachable with a token.
- **Webhooks** for incidents, measures, risks, approved documents, findings, supplier
  self-assessments and NetBox errors: no personal data in the payload, HMAC signature with
  timestamp, retries, delivery log. Targets on localhost, link-local and cloud metadata
  addresses are blocked.
- Worked example in the guide: initial assessment of new data-protection incidents with n8n and a
  **locally run** AI.

## Integrations

- **NetBox** (read-only): devices and optionally virtual machines become assets. ISMS ratings are
  never overwritten; objects missing in NetBox are marked, never deleted.
- **AI interface selectable:** Ollama or an OpenAI-compatible server (llama.cpp, LM Studio, vLLM,
  LocalAI, Open WebUI …), with connection test.
- All integrations sit under **Admin → Integrations** in sub-tabs whose order you can set.

## Evidence protection (tamper-evident audit log)

- A deliberate, irreversible admin action. From then on every audit entry goes into an
  **HMAC-SHA256 chain** with sealed segments; deleting evidence (clearing the log, demo reset,
  permanent deletion) is blocked.
- Verification in the interface, at every start and from the command line without login.
  Findings are shown with their location, an evidence copy is saved automatically.
- With MariaDB or PostgreSQL you can withdraw the application's right to change the chain; the
  commands in the guide were tried in the lab.
- It **detects** changes, it does not prevent them. It is not a certification and not legal advice.

## More frameworks, with cross-references

All built-in catalogues are **off by default** and are switched on per installation.

| Catalogue | Scope | Source / licence |
|---|---|---|
| NIST CSF 2.0 | 106 subcategories, implementation examples, NIST informative references; **cross-references to ISO/IEC 27001:2022 Annex A in both directions** | NIST CSWP 29, republished courtesy of NIST |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316: 22 standards, 43 implementation specifications (Required/Addressable) | U.S. federal regulation |
| Australia ISM / Essential Eight | 1,066 controls (OFFICIAL profile) / 126 controls (maturity levels 1–3) | ASD, CC BY 4.0 |
| EU NIS2 Implementing Regulation 2024/2690 | 53 requirements in the official de/en/fr/nl/hu/et versions | EUR-Lex |
| Hungary MK rendelet 7/2024 | 572 requirement groups by security class | official Hungarian text; English short titles are our own |

Source, version, licence and attribution are shown for each catalogue. ISO texts are still never
shipped; you import your licensed edition.

## Also new

- Login page notice about new features administrators should set up.
- Assets in the trash, filter by source; scanner import is now called "Greenbone/OpenVAS".
- New guides in six languages: SSO and LDAP, API tokens and webhooks, evidence protection, SoA
  controls and file formats, troubleshooting sign-in and integrations.

## Good to know before updating (when 1.85 is released)

- Database changes are applied automatically and are additive only.
- Back up the **data directory** also with SQLite, MariaDB or PostgreSQL: API tokens, webhooks,
  logo, sync accounts and sessions are always stored there.
- `OLLAMA_HOST`, `OLLAMA_PORT` and `OLLAMA_MODEL` are no longer read; set the AI under
  Integrations → AI or use `OLLAMA_URL`.
- Evidence protection is not switched on by the update.

Full details: [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(after the release) and the module guides in [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

---
© 2026 Claude Hecker
