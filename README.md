# Kvízové odpoledne – Stříbrná Lucie

Kvízová aplikace pro seniory a databáze 1000 otázek přepsaných z 250 kvízových kartiček.
Kvíz má dvě kola: v prvním se čtou otázky, ve druhém se otočením kartičky ukážou správné odpovědi.
V Nastavení se volí domov seniorů a pro každý domov se pamatuje, které otázky tam už zazněly.

## Struktura

| Složka | Obsah |
|---|---|
| `aplikace/` | webová aplikace: `index.html`, `otazky.json` (otázky pro aplikaci), `config.json` (výchozí hodnoty a seznam domovů) |
| `databaze/karticky.json`, `karticky.csv` | 250 kartiček po 4 otázkách, s názvy fotek |
| `databaze/otazky/` | 1000 samostatných otázek: po tématech (`pravo`, `cestina`, `zemepis`, `prirodopis`, `dejepis`) a všechny dohromady, JSON i CSV; `podtemata.jsonl` je přiřazení podtémat |
| `databaze/davky/` | zdrojové dávky přepisu po 6 kartičkách (JSONL) |
| `databaze/zaloha-kviz.txt` | záloha evidence domovů, návštěv a nastavení z databáze aplikace |
| `DATABAZE KARTICKY OBRAZKY/` | fotky kartiček (500 JPG, 2,5 GB); **v repozitáři nejsou**, jsou jen v počítači |

## Otázky

- 5 témat po 200 otázkách: Právo, Čeština, Zeměpis, Přírodopis, Dějepis.
- Každá otázka má `id` (např. `DEJ-042`), téma, podtéma, typ (výběr a/b/c, ano/ne, otevřená), odpověď, případnou poznámku a odkaz na kartičku a fotky.
- Kartička *k* odpovídá fotkám č. 2k−1 (otázky) a 2k (odpovědi) v pořadí podle názvu souboru.

## Aplikace

- Běží jako artefakt na claude.ai (název „Kvízové odpoledne“). Živá data (domovy, návštěvy, nastavení) jsou v jeho databázi.
- Design vychází z webu stribrnalucie.cz: krémová, zlatá a hnědá, písma Young Serif a Poppins.
- Otázky se losují po tématech a v jednom domově se neopakují (volitelně až po 6, 12 nebo 24 měsících).
- Zálohu evidence lze uložit do souboru v Nastavení → Záloha, nebo ji do `databaze/zaloha-kviz.txt` zapíše Claude z databáze.

## Poznámky

- Tento repozitář je soukromý. Obsahuje otázky z komerčních kvízových kartiček a po vyplnění evidence i kontakty na domovy seniorů.
- Fotky kartiček do repozitáře nepatří (velikost a autorská práva).
