# Közreműködés

*🇩🇪 [Deutsch](Mitwirken) · 🇬🇧 [English](Contributing-en) · 🇫🇷 [Français](Contributing-fr) · 🇳🇱 [Nederlands](Contributing-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Contributing-et)*

A közreműködést szívesen fogadjuk! A teljes leírás a tárolóban lévő
[CONTRIBUTING.md](https://github.com/coolstartnow/isms-builder/blob/main/CONTRIBUTING.md)
fájlban található — ez az oldal a rövid változat.

## Első lépések

```bash
git clone https://github.com/coolstartnow/isms-builder.git
cd isms-builder
npm install
cp .env.example .env     # adjust JWT_SECRET
npm start
```

## Push előtt

A CI három ponton esik el kíméletlenül. Mindhármat egyszerre ellenőrizheti:

```bash
npm run preflight
```

Ez szándékosan megegyezik azzal, amit a CI ténylegesen ellenőriz:

| Lépés | Parancs |
|---|---|
| Tesztkészlet | `npm test` |
| Rögzített függőség ellenőrzése | a `pdf-parse` pontosan `1.1.1` kell legyen (lásd: `PINNED-DEPS.md`) |
| Biztonsági audit | `npm audit --audit-level=high` |

**Opcionális automatizálás**: a `.githooks/` mappa tartalmaz egy `pre-push` hookot — munkapéldányonként
egyszer kapcsolja be: `git config core.hooksPath .githooks`. Ettől kezdve minden `git push` először a
preflightot futtatja; egyetlen pusht a `git push --no-verify` paranccsal kerülhet meg.

## Fejlesztési szabályok

- **Minden tesztnek sikeresnek kell lennie**, mielőtt PR-t nyit — futtassa: `npm run preflight`
- **Nincs új funkció teszt nélkül** — minden új modulhoz adjon hozzá tesztfájlt a `tests/` alatt
- **Modulonként egy útvonalfájl** — az új modulok a `server/routes/yourmodule.js` fájlba kerülnek
- **Modulonként egy tárolófájl** — az adathozzáférés a `server/db/yourmoduleStore.js` fájlba kerül
- **Nincsenek titkok a kódban** — használjon `.env` változókat, soha ne égessen be hitelesítő
  adatokat
- **Csak logikai törlés** — soha ne töröljön véglegesen rekordokat a tárolókból külön, erre szolgáló
  rendszergazdai végleges törlési művelet nélkül

## Biztonsági hibát talált?

**Kérjük, ne nyisson nyilvános issue-t** — használja inkább a [privát
sérülékenységbejelentést](https://github.com/coolstartnow/isms-builder/security/advisories/new).
A [SECURITY.md](https://github.com/coolstartnow/isms-builder/blob/main/SECURITY.md) leírja a
hatókört, a jóhiszemű bejelentők védelmét és azt, hogy mire számíthat reálisan.

## Jó első feladat

Keressen a követőben a
[`good first issue`](https://github.com/coolstartnow/isms-builder/issues?q=label%3A%22good+first+issue%22)
címkéjű issue-k között.
