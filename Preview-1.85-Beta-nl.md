# Voorproefje: nieuw in versie 1.85 (bèta)

*🇩🇪 [Deutsch](Vorschau-1.85-Beta) · 🇬🇧 [English](Preview-1.85-Beta-en) · 🇫🇷 [Français](Preview-1.85-Beta-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Preview-1.85-Beta-hu) · 🇪🇪 [Eesti](Preview-1.85-Beta-et)*

> **Stand: 26 november 2026 — ontwikkelversie `1.85.0-beta.13`. Nog niet gepubliceerd.**
> Deze pagina beschrijft functies in bètaontwikkeling. Ze zijn **niet beschikbaar in het
> gepubliceerde Docker-image of in een release**, en er is **geen publicatiedatum**. Omvang, namen
> en gedrag kunnen vóór de release nog veranderen. Voor productiegebruik geldt de gepubliceerde
> versie (zie [Docker](Docker-nl)).

Met 1.85 groeit ISMS Builder van een ISMS-tool uit tot een **GRC-platform** (governance, risk &
compliance): het koppelt met de systemen eromheen, houdt een auditlog bij dat manipulatie
detecteert en levert extra control-catalogi met kruisverwijzingen tussen kaders.

## Aanmelden: single sign-on en LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex e.a.): Authorization Code
  Flow met PKCE, state en nonce. Accounts ontstaan bij de eerste aanmelding; rol en functies
  (CISO, FG …) komen uit de groepen en worden bij elke aanmelding bijgewerkt. Optioneel ook
  afmelden bij de identiteitsprovider.
- **LDAP / Active Directory** op de gewone aanmeldpagina. TLS is verplicht (ldaps:// of StartTLS,
  certificaatcontrole altijd aan, eigen CA mogelijk). Wachtwoorden worden nooit opgeslagen.
- Lokale accounts worden nooit overgenomen. „Lokale aanmelding verbergen” kan alleen na een
  geslaagde test van de bron; voor noodgevallen is er een opdrachtregelhulpmiddel.

## Automatisering: API-tokens en webhooks

- **API-tokens** voor n8n, Make, Node-RED of eigen scripts: rechten per module, verplichte
  vervaldatum (hoogstens één jaar), optionele IP-lijst, intrekken, snelheidsbeperking. Beheer,
  gebruikers, instellingen, export, SSO/LDAP en 2FA zijn met een token nooit bereikbaar.
- **Webhooks** voor incidenten, maatregelen, risico's, goedgekeurde documenten, bevindingen,
  zelfbeoordelingen van leveranciers en NetBox-fouten: geen persoonsgegevens in de payload,
  HMAC-handtekening met tijdstempel, herhalingen, afleverlogboek. Doelen op localhost, link-local-
  en cloudmetadata-adressen zijn geblokkeerd.
- Praktijkvoorbeeld in de handleiding: eerste inschatting van nieuwe datalekken met n8n en een
  **lokaal draaiende** AI.

## Integraties

- **NetBox** (alleen lezen): apparaten en optioneel virtuele machines worden assets.
  ISMS-beoordelingen worden nooit overschreven; objecten die in NetBox ontbreken, worden
  gemarkeerd, nooit verwijderd.
- **AI-interface te kiezen:** Ollama of een OpenAI-compatibele server (llama.cpp, LM Studio, vLLM,
  LocalAI, Open WebUI …), met verbindingstest.
- Alle integraties staan onder **Beheer → Integraties** in subtabbladen waarvan u de volgorde kunt
  instellen.

## Bewijsbescherming (auditlog dat manipulatie detecteert)

- Een bewuste, onomkeerbare beheeractie. Daarna gaat elke auditregel in een **HMAC-SHA256-keten**
  met verzegelde segmenten; het vernietigen van bewijs (log leegmaken, demo-reset, definitief
  verwijderen) is geblokkeerd.
- Controle in de interface, bij elke start en zonder aanmelding via de opdrachtregel. Bevindingen
  worden met vindplaats getoond; er wordt automatisch een bewijskopie gemaakt.
- Bij MariaDB of PostgreSQL kunt u de applicatie het recht ontnemen om de keten te wijzigen; de
  opdrachten in de handleiding zijn in het lab beproefd.
- De bescherming **detecteert** wijzigingen, ze voorkomt ze niet. Geen certificering en geen
  juridisch advies.

## Meer kaders, met kruisverwijzingen

Alle meegeleverde catalogi staan **standaard uit** en worden per installatie ingeschakeld.

| Catalogus | Omvang | Bron / licentie |
|---|---|---|
| NIST CSF 2.0 | 106 subcategorieën, implementatievoorbeelden, informative references van NIST; **kruisverwijzingen naar ISO/IEC 27001:2022 bijlage A in beide richtingen** | NIST CSWP 29, republished courtesy of NIST |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316: 22 standaarden, 43 implementatiespecificaties (Required/Addressable) | Amerikaanse federale regelgeving |
| Australië ISM / Essential Eight | 1.066 controls (profiel OFFICIAL) / 126 controls (volwassenheidsniveaus 1–3) | ASD, CC BY 4.0 |
| EU NIS2-uitvoeringsverordening 2024/2690 | 53 eisen in de officiële versies de/en/fr/nl/hu/et | EUR-Lex |
| Hongarije MK rendelet 7/2024 | 572 groepen eisen per beveiligingsklasse | officiële Hongaarse tekst; Engelse korte titels eigen vertaling |

Bron, versie, licentie en naamsvermelding staan bij elke catalogus. ISO-teksten worden nog steeds
nooit meegeleverd; u importeert uw eigen gelicentieerde uitgave.

## Verder nieuw

- Melding op de aanmeldpagina over nieuwe functies die beheerders moeten instellen.
- Assets in de prullenbak, filter op herkomst; de scannerimport heet nu „Greenbone/OpenVAS”.
- Nieuwe handleidingen in zes talen: SSO en LDAP, API-tokens en webhooks, bewijsbescherming,
  SoA-controls en bestandsformaten, problemen oplossen bij aanmelden en integraties.

## Goed om te weten vóór de update (zodra 1.85 verschijnt)

- Databasewijzigingen gebeuren automatisch en alleen toevoegend.
- Maak ook bij SQLite, MariaDB of PostgreSQL een back-up van de **gegevensmap**: API-tokens,
  webhooks, logo, sync-accounts en sessies staan altijd daar.
- `OLLAMA_HOST`, `OLLAMA_PORT` en `OLLAMA_MODEL` worden niet meer gelezen; stel de AI in onder
  Integraties → AI of gebruik `OLLAMA_URL`.
- De update schakelt de bewijsbescherming niet in.

Alle details: [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(na de release) en de modulehandleidingen in [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs).

De Nederlandse teksten zijn onze eigen vertaling; een professionele controle wordt aanbevolen.

---
© 2026 Claude Hecker
