# PVA2 - Programování a vývoj aplikací
## Cvičení 12: Výjimky

### Jak řešit
- Cvičení má pět úkolů, každý v samostatném souboru. Soubory už v repozitáři jsou, řešení pište do nich.
- **Název funkce, parametry i jejich datové typy opište přesně ze zadání.** Podle nich se řešení automaticky vyhodnocuje.
- Každá funkce má typové anotace parametrů i návratové hodnoty.
- Program nesmí spadnout (skončit tracebackem). Uživateli vždy vypište srozumitelnou hlášku.
- Chytejte **konkrétní** výjimky (`ValueError`, `ZeroDivisionError`, …), ne `Exception` a nikdy holé `except:`.
- Pod funkce napište krátký hlavní program, který je vyzkouší.
- Po každém `git push` (ve VS Code **Commit** a **Sync Changes**) se řešení vyhodnotí a výsledek najdete v pull requestu **Feedback**. Požadavky jsou očíslované podle úkolů: A1, A2, … u úkolu A atd.

| Úkol | Soubor |
|---|---|
| A – Opakované zadání čísla | `vstup.py` |
| B – Dělení | `deleni.py` |
| C – Slovník a seznam | `vyhledani.py` |
| D – Sleva | `sleva.py` |
| E – Hádání čísla | `hra.py` |

### A – Opakované zadání čísla (`vstup.py`)

1. Napište funkci `nactiCeleCislo(vyzva: str) -> int`. Funkce zobrazí výzvu a načte vstup. Když uživatel nezadá celé číslo, vypíše hlášku a zeptá se znovu. Platné celé číslo vrátí.

    ```text
    Zadej celé číslo: abc
    Nebylo zadáno celé číslo!
    Zadej celé číslo: 12.5
    Nebylo zadáno celé číslo!
    Zadej celé číslo: 10
    ```

    Funkce vrátí `10`.

2. Napište funkci `nactiPocetKusu(vyzva: str) -> int`, která vrátí jen **kladné** celé číslo. Na text i na nulu nebo záporné číslo odpoví hláškou a zeptá se znovu. Pro vstupy `dva`, `-5`, `0`, `3` vrátí `3`.

### B – Dělení (`deleni.py`)

Napište funkci `vydel(a: str, b: str) -> str`. Parametry jsou texty, jak je zadá uživatel. Funkce je převede na celá čísla a vrátí text s výsledkem dělení, celočíselným dělením a zbytkem.

| Volání | Vrátí |
|---|---|
| `vydel("6", "4")` | `"Výsledek 1.5, celé dělení 1, zbytek 2"` |
| `vydel("6", "0")` | `"Nulou dělit nelze"` |
| `vydel("šest", "4")` | `"Zadej celá čísla"` |
| `vydel("6.5", "2")` | `"Zadej celá čísla"` |

Každou výjimku zachyťte ve vlastním bloku `except`.

### C – Slovník a seznam (`vyhledani.py`)

Program v souboru spadne hned na druhém výpisu. Nahraďte přímý přístup funkcemi:

1. `preloz(slovnik: dict[str, str], slovo: str) -> str` vrátí překlad slova. Neznámé slovo ohlásí textem `Slovo 'rat' neznám` (s hledaným slovem v apostrofech).
2. `polozka(seznam: list[str], index: int) -> str` vrátí položku seznamu na daném indexu. Neexistující index ohlásí textem `Položka 5 neexistuje` (s hledaným indexem).

Hlavní program pak vypíše `kocka`, `Slovo 'rat' neznám` a `Položka 5 neexistuje`.

### D – Sleva (`sleva.py`)

1. Napište funkci `zlevni(cena: float, sleva: int) -> float`, která vrátí cenu po slevě v procentech: `zlevni(1000, 15)` vrátí `850.0`.
    - Je-li sleva mimo rozsah 0–100 %, funkce **vyvolá** `ValueError` se zprávou, co je špatně.
    - Je-li cena záporná, funkce také vyvolá `ValueError`.
    - Funkce sama nic nevypisuje, o reakci na chybu rozhodne ten, kdo ji volá.
2. Napište funkci `popisSlevy(cena: float, sleva: int) -> str`, která zavolá `zlevni()` a vrátí text `Cena po slevě: 850.00 Kč` (cena na dvě desetinná místa). Když `zlevni()` vyvolá `ValueError`, vrátí `Neplatné zadání`.

### E – Hádání čísla (`hra.py`)

Hra v souboru spadne, když hráč zadá text nebo desetinné číslo. Doplňte do ní zpracování výjimek:

- Na neplatný vstup hra nespadne, vypíše hlášku a zeptá se znovu.
- Hláška obsahuje hodnotu, kterou hráč zadal, např. `'abc' není celé číslo, zkuste to znovu.`
- Funkčnost ověřte zadáním textu (`abc`), desetinného čísla (`12.5`) a nakonec `-1` pro konec hry.

## Licence

© Adam Fišer. Zadání cvičení je dostupné pod licencí [CC BY-NC-SA 4.0](LICENSE): uveďte autora a odkaz na zdroj, neužívejte komerčně, odvozená díla šiřte pod stejnou licencí.

Startovací kód a testy jsou pod licencí [MIT](LICENSE-CODE). Vlastní řešení zůstává dílem svého autora.
