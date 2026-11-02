# Bijdragen

*🇩🇪 [Deutsch](Mitwirken) · 🇬🇧 [English](Contributing-en) · 🇫🇷 [Français](Contributing-fr) · 🇳🇱 Nederlands · 🇭🇺 [Magyar](Contributing-hu) · 🇪🇪 [Eesti](Contributing-et)*

Bijdragen zijn van harte welkom! De volledige referentie is
[CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
in de repository — deze pagina is de korte versie.

## Aan de slag

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # adjust JWT_SECRET
npm start
```

## Voordat u pusht

De CI faalt hard op drie punten. Controleer alle drie in één keer:

```bash
npm run preflight
```

Dit is bewust identiek aan waarop de CI daadwerkelijk toetst:

| Stap | Commando |
|---|---|
| Testsuite | `npm test` |
| Controle op vastgezette afhankelijkheid | `pdf-parse` moet exact `1.1.1` zijn (zie `PINNED-DEPS.md`) |
| Beveiligingsaudit | `npm audit --audit-level=high` |

**Optionele automatisering**: een `pre-push`-hook zit in `.githooks/` — activeer die eenmalig per
werkkopie met `git config core.hooksPath .githooks`. Vanaf dat moment draait elke `git push`
eerst de preflight; een enkele push kunt u omzeilen met `git push --no-verify`.

## Ontwikkelregels

- **Alle tests moeten slagen** voordat u een PR opent — voer `npm run preflight` uit
- **Geen nieuwe functie zonder test** — voeg voor elke nieuwe module een testbestand toe onder
  `tests/`
- **Eén routebestand per module** — nieuwe modules komen in `server/routes/yourmodule.js`
- **Eén opslagbestand per module** — gegevenstoegang komt in `server/db/yourmoduleStore.js`
- **Geen geheimen in code** — gebruik `.env`-variabelen, zet nooit inloggegevens hard in de code
- **Alleen zacht verwijderen** — verwijder nooit definitief records uit opslagen zonder een
  aparte beheeractie voor definitief verwijderen

## Een beveiligingsprobleem gevonden?

**Open geen openbare issue** — gebruik in plaats daarvan het [privé melden van
kwetsbaarheden](https://github.com/coolstartnow/isms-builder/security/advisories/new).
[SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md) beschrijft de
reikwijdte, de bescherming voor melders te goeder trouw en wat u realistisch mag verwachten.

## Goede eerste issue

Zoek in de tracker naar issues met het label
[`good first issue`](https://github.com/coolstartnow/isms-builder/issues?q=label%3A%22good+first+issue%22).
