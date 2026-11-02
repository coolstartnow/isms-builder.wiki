# Kaastöö

*🇩🇪 [Deutsch](Mitwirken) · 🇬🇧 [English](Contributing-en) · 🇫🇷 [Français](Contributing-fr) · 🇳🇱 [Nederlands](Contributing-nl) · 🇭🇺 [Magyar](Contributing-hu) · 🇪🇪 Eesti*

Kaastöö on väga teretulnud! Täielik juhend on hoidlas failis
[CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md) — see
leht on lühiversioon.

## Alustamine

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # adjust JWT_SECRET
npm start
```

## Enne pushimist

CI kukub karmilt läbi kolmel põhjusel. Kontrollige kõiki kolme korraga:

```bash
npm run preflight
```

See on tahtlikult sama, mida CI tegelikult kontrollib:

| Samm | Käsk |
|---|---|
| Testikomplekt | `npm test` |
| Kinnitatud sõltuvuse kontroll | `pdf-parse` peab olema täpselt `1.1.1` (vt `PINNED-DEPS.md`) |
| Turvaaudit | `npm audit --audit-level=high` |

**Valikuline automatiseerimine**: kaustas `.githooks/` on `pre-push`-hook — lülitage see töökoopia
kohta üks kord sisse käsuga `git config core.hooksPath .githooks`. Sellest peale käivitab iga
`git push` esmalt preflight'i; üksiku pushi saab mööda minna käsuga `git push --no-verify`.

## Arendusreeglid

- **Kõik testid peavad läbima**, enne kui avate PR-i — käivitage `npm run preflight`
- **Ühtegi uut funktsiooni ilma testita** — lisage iga uue mooduli jaoks testifail kausta `tests/`
- **Üks marsruudifail mooduli kohta** — uued moodulid lähevad faili `server/routes/yourmodule.js`
- **Üks salvestusfail mooduli kohta** — andmetele juurdepääs läheb faili
  `server/db/yourmoduleStore.js`
- **Koodis ei ole saladusi** — kasutage `.env`-muutujaid, ärge kunagi kirjutage mandaate koodi
- **Ainult pehme kustutamine** — ärge kunagi kustutage kirjeid salvestitest jäädavalt ilma selleks
  ette nähtud administraatori jäädava kustutamise toiminguta

## Leidsite turvaprobleemi?

**Palun ärge avage avalikku issue't** — kasutage selle asemel [privaatset haavatavusest
teatamist](https://github.com/coolstartnow/isms-builder/security/advisories/new).
[SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md) kirjeldab ulatust,
heauskse teavitajate kaitset ja seda, mida realistlikult oodata.

## Hea esimene ülesanne

Otsige jälgijast issue'sid sildiga
[`good first issue`](https://github.com/coolstartnow/isms-builder/issues?q=label%3A%22good+first+issue%22).
