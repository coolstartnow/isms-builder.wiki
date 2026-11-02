# Preview: What's new in version 1.84 (beta)

*🇩🇪 [Deutsch](Vorschau-1.84-Beta) · 🇬🇧 English · 🇫🇷 [Français](Preview-1.84-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.84-Beta-nl) · 🇭🇺 [Magyar](Preview-1.84-Beta-hu) · 🇪🇪 [Eesti](Preview-1.84-Beta-et)*

> **Status: 2 November 2026 — development build `1.84.0-beta.35`. Not released yet.**
> This page describes features that are in beta development. They are **not available in the
> published Docker image or in any release**, and there is **no release date**. Scope, names
> and behaviour may change before the release. For production use, the published version still
> applies (see [Docker](Docker-en)).

All texts and templates are suggestions to adapt — **not legal advice** and not official
checklists. Technical texts in French, Dutch, Hungarian and Estonian are our own translations; a
professional review is recommended.

## New language: Estonian (Eesti)

Besides German, English, French, Dutch and Hungarian, **Estonian** is available as the sixth
language. It is fully implemented in the beta:

- **Interface and server messages:** all interface texts (about 2,700) and the server's message
  and label tables.
- **Content:** GDPR templates, DPIA templates with pre-check, BCM templates for BIA, plans and
  exercises, all 149 titles of the AI-draft catalogue, and the SoA/NIS2 catalogue.
- **Documentation:** the module user guides are available in Estonian (`docs/*.et.md`).
- **Demo:** a dedicated Estonian demo set with country-specific scenarios instead of a plain
  translation. The same applies to the Hungarian demo set.
- **Language selection:** Estonian appears on the login page and in the language selectors; the
  browser language `et` selects it automatically. As with French, Dutch and Hungarian:
  **our own translation, not reviewed by native speakers.**
- **AI drafts:** the request language is the interface language or English.

## Supplier self-assessment

- **Questionnaire templates** (Suppliers → Questionnaire templates): two catalogues —
  "Standard" (19 questions) and "NIS2 supplier review" (56 questions in 13 sections, structured
  along Directive (EU) 2022/2555 Art. 20, Art. 21(2)(a)–(j) and Art. 23; own wording, not an
  official checklist). Questions can be adjusted per template and per supplier, marked as
  required, and given a note. The NIS2 catalogue is available in German and English; other
  languages show English for now.
- **Language, contact person, address:** When creating a link, only the languages enabled in the
  organisation settings are offered. Each questionnaire has a contact person (pre-filled with the
  CISO); the organisation's address is maintained in the organisation settings.
- **Fillable PDF form:** The questionnaire can be downloaded as a fillable PDF (logo, address,
  contact person, yes/no fields, text fields). The access token is not contained in the PDF.
- **Enter answers manually:** Answers that arrive another way (e.g. a completed form) can be
  entered by hand.
- **Separate "mailbox" (optional):** The internal ISMS Builder does not have to be exposed to the
  internet for this. A separate small service receives the suppliers' answers and holds **no ISMS
  data**. The builder deposits questionnaires there *outbound* and fetches the answers
  *outbound*. The supplier's browser **encrypts the answers before sending** (AES-256-GCM; the key
  is wrapped with RSA-OAEP-256 for the builder's public key). The private key stays in the
  builder; the mailbox only sees ciphertext. The mailbox service is a separate project and is
  **not published yet**.

## PDF and printing

- **Selectable font** (Administration → Organisation): Liberation Sans (default), Noto Sans,
  DejaVu Sans, a **custom font** (upload) or the standard PDF font Helvetica. The bundled fonts
  contain the letters of all 24 official EU languages (checked against our own letter lists), so
  e.g. Hungarian ő/ű, Polish ł or Bulgarian and Greek text render correctly.
- Applies to all server-generated PDFs (document export, attendance confirmation, supplier form)
  **and** to the print views of the modules.
- **Code and references** (typewriter style) are set in *Nimbus Mono PS*. With Helvetica, Courier
  remains. When uploading a custom font, the server checks that it permits embedding in PDFs.

## Business continuity (BCM)

- **ISO 22301 requirements register:** chapters 4–10 as a tree with status, owners, evidence and
  links to BIA, plans and exercises, plus a coverage bar. **The standard's text is not
  shipped** — an administrator imports it from the licensed edition.
- **Templates** for BIA (8), plans (9, e.g. cyberattack/ransomware, IT emergency, power outage,
  loss of a site, supplier failure, pandemic, crisis communication) and exercises (6).
- **AI drafts** for plans and exercises through the safe dialog (see below).
- New introduction to ISO 22301 in the module guide (in our own words, no standard text).

## Data protection (GDPR)

- **DPIA:** nine templates for typical processing (e.g. video surveillance, profiling, health
  data, biometric access control, whistleblowing, recruiting), a pre-check "is a DPIA needed?",
  a review step with the data protection officer's opinion before approval, and a print view.
- **Templates** for records of processing (14), processing agreements (12), data breaches (10),
  data subject rights (10) and TOMs (24) in six languages (DE, EN, FR, NL, HU, ET). A template only pre-fills the form;
  nothing is created until you save.

## Documents and AI drafts

- **CSV export** of all documents and **CSV import** with a preview. The import only creates new
  drafts and never changes existing documents.
- **Fill placeholders** also in pasted text (`{{COMPANY_NAME}}`, `{{ISMS_OWNER}}`, … taken from
  Administration → Organisation).
- **AI drafts (policy assistant):** two ways in the same dialog — through the connected local AI
  (Ollama) or by "Copy text" to an AI of your choice. A filter blocks personal data; the title
  list has 149 entries.

## Training

- **File attachments** on training records (PDF, PNG, JPG, DOCX, XLSX, TXT up to 20 MB; extension
  and file header are checked) and an **attendance confirmation as PDF**.

## Demo

- Two additional demo accounts to separate the CISO from the data protection officer (both
  without administrator rights); see the demo guide in the system handbook.

## Feedback

Bugs and wishes are welcome via
[Issues](https://github.com/coolstartnow/isms-builder/issues) or
[Discussions](https://github.com/coolstartnow/isms-builder/discussions).

---
© 2026 Claude Hecker
