# Előzetes: újdonságok az 1.85-ös verzióban (béta)

*🇩🇪 [Deutsch](Vorschau-1.85-Beta) · 🇬🇧 [English](Preview-1.85-Beta-en) · 🇫🇷 [Français](Preview-1.85-Beta-fr) · 🇳🇱 [Nederlands](Preview-1.85-Beta-nl) · 🇭🇺 Magyar · 🇪🇪 [Eesti](Preview-1.85-Beta-et)*

> **Állapot: 2026. november 26. — fejlesztői verzió: `1.85.0-beta.13`. Még nincs kiadva.**
> Ez az oldal béta fejlesztés alatt álló funkciókat ír le. **Sem a közzétett Docker-képfájlban,
> sem egyetlen kiadásban nem érhetők el**, és **nincs megjelenési dátum**. A terjedelem, az
> elnevezések és a működés a kiadásig változhatnak. Éles használatra a közzétett verzió érvényes
> (lásd: [Docker](Docker-hu)).

Az 1.85-tel az ISMS Builder ISMS-eszközből **GRC-platformmá** (irányítás, kockázat és megfelelés)
válik: kapcsolódik a környező rendszerekhez, manipulációt felismerő auditnaplót vezet, és további
kontrollkatalógusokat hoz, keretrendszerek közötti kereszthivatkozásokkal.

## Bejelentkezés: egyszeri bejelentkezés és LDAP / Active Directory

- **OpenID Connect** (Microsoft Entra ID, Keycloak, Authentik, Okta, Dex stb.): Authorization Code
  Flow PKCE-vel, state és nonce értékkel. A fiókok az első bejelentkezéskor jönnek létre; a
  szerepkör és a funkciók (CISO, adatvédelmi tisztviselő …) a csoportokból származnak, és minden
  bejelentkezéskor frissülnek. Kérésre kijelentkezés az identitásszolgáltatónál is.
- **LDAP / Active Directory** a szokásos bejelentkezési oldalon. A TLS kötelező (ldaps:// vagy
  StartTLS, a tanúsítvány ellenőrzése mindig be van kapcsolva, saját CA lehetséges). A jelszavakat
  soha nem tárolja.
- Helyi fiókot soha nem vesz át. A „Helyi bejelentkezés elrejtése” csak a forrás sikeres tesztje
  után lehetséges; vészhelyzetre parancssori eszköz áll rendelkezésre.

## Automatizálás: API-tokenek és webhookok

- **API-tokenek** n8n, Make, Node-RED vagy saját szkriptek számára: jogok modulonként, kötelező
  lejárat (legfeljebb egy év), opcionális IP-lista, visszavonás, sebességkorlát. Az
  adminisztráció, a felhasználók, a beállítások, az export, az SSO/LDAP és a 2FA tokennel soha
  nem érhető el.
- **Webhookok** incidensekhez, intézkedésekhez, kockázatokhoz, jóváhagyott dokumentumokhoz,
  megállapításokhoz, beszállítói önértékelésekhez és NetBox-hibákhoz: személyes adat nélküli
  tartalom, HMAC-aláírás időbélyeggel, ismétlések, kézbesítési napló. A localhostra, link-local és
  felhős metaadat-címekre mutató célok tiltottak.
- Gyakorlati példa az útmutatóban: új adatvédelmi incidensek első értékelése n8n-nel és **helyben
  futó** MI-vel.

## Integrációk

- **NetBox** (csak olvasás): az eszközökből és opcionálisan a virtuális gépekből eszközök
  (assetek) lesznek. Az ISMS-értékeléseket soha nem írja felül; a NetBoxból hiányzó objektumokat
  megjelöli, soha nem törli.
- **Választható MI-felület:** Ollama vagy OpenAI-kompatibilis szerver (llama.cpp, LM Studio, vLLM,
  LocalAI, Open WebUI …), kapcsolatteszttel.
- Minden integráció az **Adminisztráció → Integrációk** alatt, alfüleken található, amelyek
  sorrendje beállítható.

## Bizonyítékvédelem (manipulációt felismerő auditnapló)

- Tudatos, visszafordíthatatlan rendszergazdai művelet. Ezután minden auditbejegyzés egy
  **HMAC-SHA256 láncba** kerül, lepecsételt szakaszokkal; a bizonyítékok megsemmisítése (napló
  ürítése, demó-visszaállítás, végleges törlés) tiltott.
- Ellenőrzés a felületen, minden indításkor és bejelentkezés nélkül a parancssorból. Az
  eltéréseket helymegjelöléssel mutatja, és automatikusan bizonyítékmentést készít.
- MariaDB vagy PostgreSQL esetén megvonható az alkalmazás joga a lánc módosítására; az
  útmutató parancsait a laborban kipróbáltuk.
- A védelem **felismeri** a módosításokat, nem akadályozza meg őket. Nem tanúsítvány és nem jogi
  tanácsadás.

## Több keretrendszer, kereszthivatkozásokkal

Minden mellékelt katalógus **alapértelmezés szerint ki van kapcsolva**, és telepítésenként
kapcsolható be.

| Katalógus | Terjedelem | Forrás / licenc |
|---|---|---|
| NIST CSF 2.0 | 106 alkategória, megvalósítási példák, a NIST informatív hivatkozásai; **kereszthivatkozások az ISO/IEC 27001:2022 A mellékletére mindkét irányban** | NIST CSWP 29, a NIST engedélyével újraközölve |
| HIPAA Security Rule | 45 CFR §§ 164.308–164.316: 22 szabvány, 43 megvalósítási előírás (Required/Addressable) | amerikai szövetségi jogszabály |
| Ausztrália ISM / Essential Eight | 1066 kontroll (OFFICIAL profil) / 126 kontroll (1–3. érettségi szint) | ASD, CC BY 4.0 |
| (EU) 2024/2690 NIS2 végrehajtási rendelet | 53 követelmény a hivatalos de/en/fr/nl/hu/et nyelvi változatban | EUR-Lex |
| Magyarország 7/2024. (VI. 24.) MK rendelet | 572 követelménycsoport biztonsági osztályonként | hivatalos magyar szöveg; az angol rövid címek saját fordítás |

Minden katalógusnál szerepel a forrás, a változat, a licenc és a forrásmegjelölés. ISO-szövegeket
továbbra sem mellékelünk; a licencelt kiadást Ön importálja.

## További újdonságok

- Értesítés a bejelentkezési oldalon az új funkciókról, amelyeket a rendszergazdáknak be kell
  állítaniuk.
- Eszközök a lomtárban, szűrés eredet szerint; a szkenner-import neve mostantól
  „Greenbone/OpenVAS”.
- Új útmutatók hat nyelven: SSO és LDAP, API-tokenek és webhookok, bizonyítékvédelem, SoA-kontrollok
  és fájlformátumok, hibaelhárítás bejelentkezésnél és integrációknál.

## Jó tudni a frissítés előtt (az 1.85 megjelenésekor)

- Az adatbázis-módosítások automatikusan és csak hozzáadással történnek.
- SQLite, MariaDB vagy PostgreSQL esetén is mentse az **adatkönyvtárat**: az API-tokenek, a
  webhookok, az embléma, a szinkronfiókok és a munkamenetek mindig ott vannak.
- Az `OLLAMA_HOST`, `OLLAMA_PORT` és `OLLAMA_MODEL` változókat már nem olvassa; az MI-t az
  Integrációk → AI alatt állítsa be, vagy használja az `OLLAMA_URL` változót.
- A frissítés nem kapcsolja be a bizonyítékvédelmet.

Minden részlet: [CHANGELOG](https://github.com/coolstartnow/isms-builder/blob/main/CHANGELOG.md)
(a kiadás után) és a modul-útmutatók a [`docs/`](https://github.com/coolstartnow/isms-builder/tree/main/docs) könyvtárban.

A magyar szövegek saját fordításunk; szakmai átnézés ajánlott.

---
© 2026 Claude Hecker
