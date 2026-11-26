# FAQ

*🇩🇪 [Deutsch](FAQ) · 🇬🇧 English · 🇫🇷 [Français](FAQ-fr) · 🇳🇱 [Nederlands](FAQ-nl) · 🇭🇺 [Magyar](FAQ-hu) · 🇪🇪 [Eesti](FAQ-et)*

### Is ISMS Builder a hosted service?

No. ISMS Builder is self-hosted only — no cloud, no SaaS fees, no managed service.
Deployment, TLS, hardening, backups, updates, and access control are yours. See [Home](Home-en)
for the full intended use and scope.

### Is ISMS Builder a GRC tool?

Yes. Besides the ISMS core (policies, SoA, risks, assets, measures) it covers governance
(management reviews, policy acknowledgements, audit programmes), risk (risk register, BIA,
suppliers) and compliance (several frameworks with cross-references, GDPR, NIS2 reporting
deadlines, audit evidence). With 1.85 (beta) it adds NIST CSF 2.0, the HIPAA Security Rule and
a tamper-evident audit log.

### Is ISMS Builder multi-tenant?

Not at the moment. One installation serves one organisation; a group structure (holding and
subsidiaries) is mapped with *Entities*. Several organisations — for example a consultant's
clients — run in separate instances, e.g. one Docker container with its own data directory each.

### Can I work offline, e.g. while travelling?

Yes, with the Android app: it works offline and synchronises with the server over Wi-Fi or a
file bundle (mobile sync, requires `STORAGE_BACKEND=json`). The app is not publicly released yet.

### Does ISMS Builder replace certification or legal advice?

No. The tool helps organise and evidence the work towards ISO 27001, NIS2, GDPR/DSGVO,
and BSI IT-Grundschutz — the actual assessment remains yours and your auditor's.

### What's the fastest way to get started?

Easiest via the published Docker image, see [Docker: Using the image & environment
variables](Docker-en). For a local Node.js install without Docker:

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # set JWT_SECRET to a long random value: openssl rand -hex 32
npm start
```

Log in with `admin@example.com` / `adminpass` — change the password immediately. With `NODE_ENV=production` (always the case in the Docker image) the server does not start with a missing, short or placeholder `JWT_SECRET` since 1.80.1.

### Why aren't the ISO 27001 controls included?

Because ISO 27001, ISO 9000, and ISO 9001 are copyright-protected standards that cannot
be redistributed without a licence. BSI IT-Grundschutz, NIS2, EUCS, EU AI Act, and CRA
are fully pre-installed instead, since they're based on publicly available legislation.
Details: [Architecture & Modules](Architecture-and-Modules-en).

### How do I move from demo data to real production use?

You don't: **demo and production are never mixed.** Production is always a **fresh
installation** — set up a new instance (`STORAGE_BACKEND=json` is the recommended default),
create your own administrator and set your own secrets. *Demo Reset* and *Demo Import* are
functions of the demo instance only and are not a backup, restore or migration tool;
*Demo Import* works with `STORAGE_BACKEND=json` only. To move an existing JSON instance to
SQLite, MariaDB or PostgreSQL, use `node tools/migrate-json-to-knex.js` (steps in the
"Umstellung" section of
[`docs/ISMS-build-documentation.md`](https://github.com/coolstartnow/isms-builder/blob/main/docs/ISMS-build-documentation.md)).

### Where do I report bugs or security issues?

Regular bugs/feature requests as a [GitHub Issue](https://github.com/coolstartnow/isms-builder/issues).
**Please don't report security issues publicly** — use [private vulnerability
reporting](https://github.com/coolstartnow/isms-builder/security/advisories/new) instead,
details in [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md).

### Who maintains the project, and how fast is the response time?

One person, alongside a full-time job. Issues and discussions are usually answered
within days; security reports are prioritised. For fixed timelines or guaranteed
response times, a commercial vendor is the honest recommendation.
