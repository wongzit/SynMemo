# SynMemo

A personal reference library for planning organic syntheses. Use the tables to find similar scaffolds, compare reaction conditions and trace a route back to its source.

**[Open the Excel workbook](database/Organic_synthesis.xlsx)** for all four tables and the `START.HERE` guide. To read the tables directly on GitHub, use the CSV links below.

| Table | What it records |
| --- | --- |
| [Routes](sheets/Routes.csv) | One route per target and strategy, including any reported overall yield |
| [Steps](sheets/Steps.csv) | One operation per row, with reactants, products, conditions, yield basis and purification |
| [Compounds](sheets/Compounds.csv) | Structures, compound classes, scaffolds, functional groups and stereochemistry |
| [Sources](sheets/Sources.csv) | File names, citations, identifiers and any gaps in the available material |

## Literature

[Berger et al. (2026), dithia[7]helicenes and diindenoperylenes](sources/S001/) includes the route map, 19 chemical operations, two chiral separations, structure data and a check on the reported yield of compound 5. [DOI 10.1039/D5QO01701G](https://doi.org/10.1039/D5QO01701G)

## Find a precedent

1. Search **Compounds** for a scaffold or functional group. Take the compound ID to **Steps** and look for it under input IDs or product ID.
2. Follow the route ID to **Routes** for the complete sequence. Compare yields only after checking the measurement method and the steps covered.
3. Use the source ID and page, scheme or example to check the original report.

## Add a record

Keep the workbook and CSV tables together in this repository. Update the workbook first and refresh the affected CSV exports in the same commit. Each CSV contains the table header and populated records, without blank template rows. The files do not sync automatically.

Give each [source file](sources/) a stable ID such as `S001`. Keep the original compound labels and record the exact location of each reaction. Mark inferred classifications and unclear details. Leave unknown numeric values blank. Record a combined yield only once, on the final step it covers.

**Public repository.** Only include files suitable for public distribution. For restricted articles, record the citation, DOI and relevant page or scheme instead.
