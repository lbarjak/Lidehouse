# Lidehouse – modernizálási audit

## Cél és hatókör

A meglévő Meteor alkalmazás teljes, bizonyítékokon alapuló átvilágítása a modernizálási döntések előtt. Kiindulás: a fork master ága az audit ág létrehozásakor. Az eredeti edemo/Lidehouse és a fork master ága változatlan marad. A telepítési projekt külön repository-ban folytatódik.

## Munkaszabályok

- Az alkalmazáskódot, függőségeket, adatbázisokat és működő szolgáltatásokat az audit nem módosítja.
- Csak az audit/modernization ág dokumentációja írható.
- Minden megállapítás mellett legyen forrásútvonal, vizsgált commit, lehetőség szerint sorszám és reprodukálható bizonyíték.
- Elkülönítendő: bizonyított hiba, valószínű kockázat, ellenőrizendő hipotézis, nem vizsgált terület.
- Titkok, személyes adatok és éles beállítások nem kerülhetnek a jelentésekbe.
- A helyi elemzőeszközök futtatása és tesztek csak elkülönített környezetben, szükség szerint külön jóváhagyással történhetnek.
- A teljes lefedettséget fájlleltárral kell igazolni; mintavétel nem nevezhető teljes auditnak.
- Minden jelentés a repository-ba kerül. A bizonytalan eseteket nyitott kérdésként kell rögzíteni.
- A modernizálási implementáció külön jóváhagyást igényel.

## Vizsgálati terv

| Állapot | Dokumentum | Tartalom |
|---|---|---|
| 🟨 Következő | 01-code-inventory.md | Teljes fájlleltár, méret, nyelvek, saját és vendorizált kód |
| ⬜ Tervezett | 02-architecture.md | Modulok, belépési pontok, függőségek |
| ⬜ Tervezett | 03-dependencies.md | Meteor és npm csomagok, kompatibilitás, sérülékenységek |
| ⬜ Tervezett | 04-custom-packages.md | Helyi csomagok, upstream eltérések |
| ⬜ Tervezett | 05-security.md | Jogosultságok, publikációk, metódusok, titkok |
| ⬜ Tervezett | 06-database.md | Sémák, indexek, migrációk, GridFS |
| ⬜ Tervezett | 07-business-logic.md | Könyvelés, közösségek, szavazások és invariánsok |
| ⬜ Tervezett | 08-frontend.md | Blaze, AutoForm, Bootstrap, jQuery |
| ⬜ Tervezett | 09-testing.md | Tesztleltár, tényleges tesztfelfedezés, lefedettség |
| ⬜ Tervezett | 10-code-quality.md | Ismétlődés, elavult és potenciálisan holt kód |
| ⬜ Tervezett | 11-external-services.md | E-mail, OAuth, push, Kadira |
| ⬜ Tervezett | 12-migration-feasibility.md | Meteor 2/3, Node, MongoDB, async kompatibilitás |
| ⬜ Tervezett | MODERNIZATION-ROADMAP.md | Prioritások, függőségek, tesztelés, visszaállítás |

## Első vizsgálat

Rögzíteni kell a pontos kiinduló commitot, a teljes követett fájllistát és a kategorizálás módszerét. Külön kezelendők a bináris állományok, generált fájlok, vendorizált csomagok és saját források. A jelentés tartalmazza a kizárásokat és az esetleges hozzáférési korlátokat. Az architektúra vizsgálata erre a leltárra épül.

## Előzetes irány

A Meteor és Blaze megtartása munkahipotézis, nem végleges döntés. A Meteor 1 → 2 → 3 útvonal és az adatbázis-frissítés megvalósíthatóságát a konkrét verziók és csomagok alapján kell ellenőrizni. Teljes újraírás nem előfeltétel.
