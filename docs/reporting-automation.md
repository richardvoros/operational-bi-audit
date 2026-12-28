# Reporting Automation & Process Improvement / Riportautomatizálás

## Magyar

Az ismétlődő Excel-alapú adat-előkészítés és riportolás egyszerűsítésének célja a manuális műveletek csökkentése, az ellenőrizhetőség és az újrafelhasználhatóság javítása. A Power Query alkalmas a beolvasási és transzformációs lépések rögzítésére és ismételt futtatására.

```mermaid
flowchart TD
 A[Forrásadatok] --> B[Power Query: beolvasás és tisztítás]
 B --> C[Egységesítés és összekapcsolás]
 C --> D[Üzleti szabályok és ellenőrzés]
 D --> E[Excel riport]
 D --> F[Eltérések felülvizsgálata]
```

Az ábra általánosított módszertani modell, nem munkahelyi rendszer dokumentációja.

| AS-IS: manuális minta | TO-BE: automatizált minta |
|---|---|
| Ismételt másolás és formázás | Rögzített transzformációk |
| Kézi összesítés | Frissíthető lekérdezések |
| Eseti ellenőrzés | Dokumentált ellenőrzési pontok |

### Szemléltető tesztadatok

| Azonosító | Kategória | Érték |
|---|---|---:|
| T01 | A | 10 |
| T02 | A | 20 |
| T03 | B | 15 |

Elvárt összesítés: A = 30, B = 15, összesen = 45. A példa teljesen mesterséges; nem futtatott Power Query-teszt és nem tényleges üzemi adat.

A bemutató nem közöl munkáltatói adatokat, belső eljárásokat vagy igazolatlan megtakarítási mutatókat.

## English

The objective of reporting automation is to reduce repetitive manual preparation and improve repeatability, traceability and data quality. Excel Power Query supports reusable import and transformation steps.

```mermaid
flowchart TD
 A[Source data] --> B[Power Query: import and clean]
 B --> C[Standardize and combine]
 C --> D[Business rules and validation]
 D --> E[Excel report]
 D --> F[Exception review]
```

This is a conceptual workflow, not documentation of an employer system. The synthetic example above has expected category totals of 30 and 15, with a grand total of 45. It is not an executed Power Query test. No confidential information or unverified savings are disclosed.

[Back to portfolio](../README.md)

![Reporting automation – synthetic input, transformation and expected output](images/reporting-automation.svg)

## Reprodukálható Power Query M példa / Reproducible M example

Az alábbi önálló példa nem igényel külső fájlt. / This standalone example requires no external file.

```powerquery
let
    Source = #table(type table [ID = text, Category = text, Amount = number],
        {{"T01", "A", 10}, {"T02", "A", 20}, {"T03", "B", 15}}),
    Grouped = Table.Group(Source, {"Category"},
        {{"Total", each List.Sum([Amount]), type number}}),
    Result = Table.Sort(Grouped, {{"Category", Order.Ascending}})
in
    Result
```

| Category | Expected total |
|---|---:|
| A | 30 |
| B | 15 |

A bemeneti és kimeneti összegek egyezésének elvárt értéke 45. A kód Excel Power Query Speciális szerkesztőjébe illeszthető. A tényleges Excel-futtatás még nincs igazolva. / Expected reconciliation total: 45. Paste into the Power Query Advanced Editor. Execution in Excel has not yet been verified.
